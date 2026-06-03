# Data

This folder contains the dataset used by the notebook.

## File

- `Data_final_project.csv` (5.8 MB): Phase Space Density (PSD) observations on a uniform space-time grid. Three columns: `Time` (t), `Space` (x), and `PSD` (the variable $u$ in the diffusion equation). The data has been pre-processed and interpolated onto a uniform grid; the original measurements are unstructured in time and space.

## Grid

- Spatial: 50 points
- Temporal: 2,000 points
- Total: 100,000 rows

## Source

The data is derived from measurements taken by NASA's Van Allen Probes mission (formerly the Radiation Belt Storm Probes), which operated from 2012 to 2019. The mission provided high-resolution observations of the Earth's radiation belts, including the Phase Space Density of energetic electrons.

For background on the mission and access to the raw data:

- Van Allen Probes overview: <https://www.nasa.gov/mission/van-allen-probes/>
- NASA Heliophysics data archive: <https://spdf.gsfc.nasa.gov/>

## License

NASA Van Allen Probes data is publicly available and may be used for research and educational purposes. Specific citation and acknowledgement requirements are described on the NASA mission pages linked above.
