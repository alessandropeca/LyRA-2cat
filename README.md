# LyRA-2cat

LyRA-2cat matches sources between one primary and one secondary astronomical
catalog using positional information and, optionally, magnitude priors. It can
work with overlapping or non-overlapping catalogs and different positional
uncertainties. Each run accepts one secondary catalog.

LyRA-2cat extends LYR (Nanni et al. 2020; Peca et al. 2021). It is an earlier
implementation of [LyRA](https://github.com/alessandropeca/LyRA), the method
used in [AGN-DB](https://arxiv.org/abs/2609.04322). The version described in
the paper matches multiple catalogs simultaneously, without a designated
primary catalog.

## Requirements

Install Python 3 and the required packages:

```bash
python -m pip install numpy scipy scikit-learn pandas matplotlib ipython
```

For FITS input, also install `astropy`:

```bash
python -m pip install astropy
```

Run the commands below from the repository directory. LyRA-2cat is not currently
an installable package. If your environment uses `anapython`, substitute it for
`python`.

## Input catalogs

The primary and secondary catalogs can be CSV files or FITS tables.

- By default, each catalog needs `ID`, `RA`, and `DEC` columns. Coordinates
  must be in degrees.
- Positional errors can be constants or column names in their respective
  catalogs. Errors and angular resolution are in arcseconds.
- Magnitude columns, when used, must be in the primary catalog.

Use `python LYRA_main.py --help` to see all options.

## Examples

Replace the sample paths and column names with those of your catalogs. Create
the output directory first, and end output paths with `/`.

### Positional matching

```bash
mkdir -p results
python LYRA_main.py 7.0 0.1 1.0 \
  data/primary.csv data/secondary.csv \
  --path_output results/ \
  --filename_LR positional_matches \
  --filename_outinfo positional_info.txt
```

Here `7.0` is the angular-resolution/search-radius setting, and `0.1` and
`1.0` are the primary and secondary positional errors. Without `--mag_col`,
the program uses positional matching.

### Magnitude priors and custom columns

```bash
mkdir -p results
python LYRA_main.py 7.0 0.1 POS_ERR \
  data/primary.csv data/secondary.csv \
  --ID_prim sdss_iac_id --ID_sec XID_tmp \
  --RA_prim ALPHA_J2000 --DEC_prim DELTA_J2000 \
  --mag_col MAG_AUTO_u,MAG_AUTO_g,MAG_AUTO_r,MAG_AUTO_i,MAG_AUTO_z \
  --nomag 99 --custom_RC_threshold 3 \
  --path_LR results/ --path_output results/ --path_images results/ \
  --filename_LR magnitude_matches \
  --filename_outinfo magnitude_info.txt \
  --save_images True
```

`POS_ERR` is a column in the secondary catalog. The magnitude columns and
missing-value marker `99` refer to the primary catalog. Use `--mag_col` to
specify comma-separated magnitude columns.

For custom secondary coordinates, use `--RA_sec` and `--DEC_sec`. The same
options work with FITS tables; replace the input paths and use the relevant
column names.

## Output

The examples write a match table and a run-information file to `results/`.
Pass `--filename_LR` without `.csv`; the program adds the extension. With
`--save_images True`, plots are written under `--path_images`.

The default output filenames are `tmp_table.csv` and `tmp_info`.

## Citation

If you use LyRA-2cat, please cite [Peca et al. (2026), *AGN-DB: A Unified
Multi-Wavelength Database of Active Galactic
Nuclei*](https://arxiv.org/abs/2609.04322).

## License and contact

[GNU General Public License v3](LICENSE).

Questions: peca.alessandro@gmail.com.
