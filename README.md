# DarkRadioBursts_FRBs

Supplementary catalogs of newly localized Fast Radio Burst (FRB) host galaxy candidates, presented in the paper:  
**"Dark Radio Bursts: Cosmological Constraints From A Newly Localized Sample of FRBs"**.

## Contents

This repository contains two machine-readable catalogs (CSV format) of FRB-host galaxy associations, selected via machine learning reconstructions of the extragalactic dispersion measure relation, $\mathrm{DM_{ext}}(z)$:

* **Catalog_ANN.csv** — 274 FRB-host associations selected using the Artificial Neural Network (ANN) reconstruction.
* **Catalog_SVM.csv** — 243 FRB-host associations selected using the Support Vector Machine (SVM) reconstruction.

*Note: Both catalogs are restricted to the photometric redshift range $z_{\rm photo} < 0.5$.*

## Catalog Description

Both catalogs contain the following columns:

| Column         | Description                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------- |
| FRB_Name       | FRB name or identifier.                                                                                 |
| Survey         | Telescope or collaboration responsible for the detection.                                               |
| RA             | Right Ascension of the host galaxy candidate (J2000, degrees).                                          |
| Dec            | Declination of the host galaxy candidate (J2000, degrees).                                              |
| z_photo        | Photometric redshift of the associated host galaxy candidate.                                           |
| u_z_photo      | Uncertainty in the photometric redshift.                                                                |
| DM_MW          | Milky Way foreground contribution to the dispersion measure (pc cm$^{-3}$).                             |
| DM_obs         | Observed dispersion measure of the FRB (pc cm$^{-3}$).                                                  |


*(Note: The selection pipeline utilized the extragalactic component, $\mathrm{DM_{ext}} = \mathrm{DM_{obs}} - \mathrm{DM_{MW}} - \mathrm{DM_{halo}}$, to ensure consistency with the reconstructed $\mathrm{DM_{ext}}(z)$ relation).*

## Notes

The candidates in these catalogs were selected based on a strict two-dimensional $3\sigma$ consistency cut in both photometric redshift and dispersion measure against the machine learning reconstructions. While these are photometric associations and not spectroscopically confirmed hosts, their distribution in the $\mathrm{DM_{ext}}$--$z$ plane is fully consistent with the well-localized FRB sample from the literature, validating the reliability of the selection pipeline.

For a detailed description of the machine learning methods, selection criteria, and cosmological analysis, please refer to the associated paper.

## Citation

If you use these catalogs in your research, please cite the associated paper:

%```bibtex
%@article{Lemos2024,
%  title={Dark Radio Bursts: Cosmological Constraints From A Newly Localized sample of FRBs},
%  author={Lemos, T. and [Coautores]},
%  journal={Nome da Revista},
%  year={2024},
%  doi={10.xxxx/xxxxx}
%}
