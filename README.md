# Photometry Transformation Tool

A comprehensive Python toolkit for processing astronomical photometry data and generating AAVSO-format reports.

## Features

- **Command-line tool** (`analyze_photometry.py`) for batch processing
- **GUI application** (`photometry_gui.py`) for interactive analysis
- **AAVSO catalog integration** - automatic comparison star matching
- **Transformation computation** - fits V_standard = V_instrumental + ZP + k*color
- **Time series visualization** - plots T1 (target) and T2 (check star) lightcurves
- **AAVSO Extended Format output** - ready for direct submission

## Installation

### Requirements
```bash
pip install matplotlib
```

Standard library modules used: tkinter, argparse, configparser, csv, json, math, statistics, urllib

## Usage

### GUI Application (Recommended)

Launch the GUI:
```bash
python photometry_gui.py
```

#### Workflow:
1. **Configuration Tab**:
   - Select your `.tbl` photometry file
   - (Optional) Select transformation coefficient file
   - Enter target AUID (e.g., `000-BQH-515`)
   - Set observer code (e.g., `KSCA`)
   - Configure AAVSO search parameters
   - Choose output filename for AAVSO report

2. **Process Transformation**:
   - Click "Process Transformation" button
   - Monitor status messages in the log
   - Automatic star matching with 2 arcsec tolerance
   - Uses median color of comparison stars for T1

3. **Time Series Plot Tab**:
   - View T1 (blue line) - your variable target
   - View T2 (red line) - check star for quality control
   - T2 should be stable; T1 shows variability

4. **Results Tab**:
   - Detailed transformation parameters
   - Individual measurements for both stars
   - Statistical summary

5. **Export AAVSO Report**:
   - Click "Export AAVSO Report" when satisfied
   - Generates Extended Format file ready for submission

### Command-Line Tool

Basic presence check:
```bash
python analyze_photometry.py G5903.00430_20251015_phot.tbl
```

With AAVSO transformation:
```bash
python analyze_photometry.py G5903.00430_20251015_phot.tbl --fetch-aavso --transform
```

Full options:
```bash
python analyze_photometry.py photometry.tbl \
  --fetch-aavso \
  --transform \
  --color-basis vi \
  --match-tolerance 0.033 \
  --aavso-radius 30.0 \
  --aavso-mag-limit 15.0
```

## Key Parameters

### Match Tolerance
- **Default**: 2 arcseconds (0.033 arcmin)
- Stars must be within this distance to be matched
- Typical astrometric precision: 0.01-0.1 arcsec

### Color Basis
- **bv**: B-V color index
- **vr**: V-R color index  
- **vi**: V-I color index (default)
- Choose based on available filters

### AAVSO Search
- **Radius**: 30 arcmin default (search area around target)
- **Magnitude Limit**: 15.0 default (faint limit for comp stars)

## Transformation Method

The tool implements differential photometry with color correction:

```
V_standard = V_instrumental + ZP + k × color
```

Where:
- **ZP** = zero point (fitted from comparison stars)
- **k** = color coefficient (extinction + transformation)
- **color** = median color of matched comparison stars

### T1 Color Handling
Since T1 is a variable star with potentially varying color:
- Uses **median color** of all matched comparison stars
- Assumes T1 color similar to ensemble
- More accurate than assuming color=0

### Quality Metrics
- **RMS residual**: scatter in transformation fit (typically <0.02 mag)
- **T2 stability**: check star should have σ < 0.03 mag
- **Number of stars**: more comparison stars = better fit

## Output Format

### AAVSO Extended Format
```
#TYPE=Extended
#OBSCODE=KSCA
#SOFTWARE=Photometry Transformation Tool v1.0
#DELIM=,
#DATE=HJD
#OBSTYPE=CCD
#NAME,DATE,MAG,MERR,FILT,TRANS,MTYPE,CNAME,CMAG,KNAME,KMAG,AMASS,GROUP,CHART,NOTES
000-BQH-515,2460964.063440,11.827,0.012,V,YES,STD,ENSEMBLE,na,T2,12.512,1.024,1,na,|ZP=-0.0004|K=-0.0064|RMS=0.0116
```

Fields include:
- **NAME**: AAVSO Unique Identifier
- **DATE**: Heliocentric Julian Date
- **MAG**: Transformed standard V magnitude
- **MERR**: Magnitude uncertainty
- **TRANS**: YES (transformation applied)
- **KMAG**: Check star (T2) magnitude
- **NOTES**: Transformation parameters

## Example Session

Using the provided test data:

```bash
python photometry_gui.py
```

1. Load `G5903.00430_20251015_phot.tbl`
2. Set AUID: `000-BQH-515`
3. Click "Process Transformation"
4. Results:
   - Matched 5 comparison stars (C3, C4, C5, C6, T2)
   - ZP = -0.0004 mag, k = -0.0064 mag/VI
   - RMS = 0.0116 mag
   - T1: 11.8795 ± 0.1466 mag (341 obs) - **clear variability**
   - T2: 12.5028 ± 0.0236 mag (341 obs) - **stable check star**
5. Export to `AAVSO_AID_Report_KSCA_000BQH515_[timestamp].txt`

## Files in This Package

- **`analyze_photometry.py`**: Core analysis engine (CLI)
- **`photometry_gui.py`**: Tkinter GUI application
- **`transform_coeffs_short.txt`**: Example transformation coefficients
- **`G5903.00430_20251015_phot.tbl`**: Example photometry table
- **`AAVSO_AID_Report_*.txt`**: Example AAVSO format output

## Tips

1. **Reality Check**: Always inspect the time series plot
   - T2 should be nearly flat (good check star)
   - T1 should show the expected variability
   - Outliers may indicate cosmic rays or tracking errors

2. **Star Matching**: If matching fails:
   - Increase match tolerance slightly
   - Check RA/Dec in photometry file are correct
   - Verify AAVSO search radius includes comp stars

3. **Transformation Quality**:
   - RMS < 0.02 mag: excellent
   - RMS 0.02-0.05 mag: good
   - RMS > 0.05 mag: check for systematic errors

4. **Color Basis Selection**:
   - Use filters you actually observed
   - V-I most common for CCD photometry
   - B-V traditional for photovisual

## Troubleshooting

**"No comparison stars matched"**
- Increase match tolerance (try 5 arcsec)
- Check photometry table has RA_C3, DEC_C3, etc.
- Verify coordinates are in degrees

**"HTTP 400 Bad Request from AAVSO"**
- Check internet connection
- Verify RA/Dec are reasonable (0-360°, -90 to +90°)

**"matplotlib not found"**
```bash
pip install matplotlib
```

**GUI doesn't launch**
- Ensure tkinter is installed (included with Python on most systems)
- On Linux: `sudo apt-get install python3-tk`

## References

- AAVSO: https://www.aavso.org/
- AAVSO Extended Format: https://www.aavso.org/aavso-extended-file-format
- Variable Star Plotter (VSP): https://apps.aavso.org/vsp/

## License

This tool is provided for astronomical research and AAVSO submissions. Use freely and cite appropriately in publications.

## Support

For issues or questions:
- Check the status log in GUI for detailed error messages
- Verify input file formats match examples
- Ensure all required columns present in photometry table

---
**Version**: 1.0  
**Last Updated**: October 2025
