# An Energy Loss-Based Vehicular Injury Severity Model

## Contribution

This paper introduces an injury-severity model grounded in the physical energy lost during two-vehicle collisions. Combining crash mechanics with NASS/CDS observations, it relates vehicle and impact conditions to occupant injury and offers a more interpretable bridge between collision dynamics and statistical safety prediction.

This folder documents the available archival boundary for Ji and Levinson (2020), Accident Analysis and Prevention 146, 105730, DOI: https://doi.org/10.1016/j.aap.2020.105730.

## Decision

No separate local data/code package is staged. The final paper states that the empirical source is the public NHTSA National Automotive Sampling System / Crashworthiness Data System (NASS/CDS), using passenger-car two-vehicle crashes for 2009-2015. The paper describes the key processing steps: vehicle-level observations, RFE and high-correlation feature reduction, removal of missing MAIS/weight/Delta-V records, MICE imputation for other variables, and a resulting 1,234-case all-type modeling dataset.

The prior audit row incorrectly described this as a CIREN-source paper. The final paper text supports NASS/CDS instead.

## Contents

- `paper/An_Energy_Loss_Based_Vehicular_Injury_Severity_Model.pdf`: final local Elsevier PDF reference copy.
- `metadata/PUBLIC_REFERENCE_LINKS.csv`: DOI and public NHTSA source-data links.
- `metadata/SOURCE_FILE_DECISIONS.csv`: files checked and archive decisions.
- `metadata/SEARCH_LOG.csv`: audit trail.

## Not Included

Raw NASS/CDS source data are not duplicated here because they are public agency records. Manuscript drafts, response letters, TeX support files, and generated paper figures are not staged as data/code. No executable analysis script or final derived crash-level modeling table was found locally.

<!-- topic-shared-source: two-vehicle-crash-injury-severity-nass-cds-2020 -->
## Ang Ji Dissertation Source Update

Ang Ji provided a paper-sorted dissertation-folder export and described this bundle as final code/data for this paper family.

Shared source staged in this repository:

`../../../_shared_sources/two-vehicle-crash-injury-severity-nass-cds-2020`

Shared source ID: `two-vehicle-crash-injury-severity-nass-cds-2020`

What was added:

- `files/injury_severity_energy_loss_2020/`: received code/data/results files.
- `SOURCE_MANIFEST.csv`: per-file source path, staged path, size, SHA-256, role, and Git LFS recommendation.
- `SOURCE_PROVENANCE_NOTE.md`: provenance note from Ang's explanation.
- `GIT_LFS_RECOMMENDATIONS.gitattributes`: patterns to review before GitHub upload.

Release and validation status:

public_candidate_with_git_lfs_and_source_data_provenance_review

Validation note:

Ang Ji stated these two 2020 papers use the same open-access NASS/CDS dataset and similar processing methods; the R and data files were kept together because the workflows are mixed.
<!-- /topic-shared-source: two-vehicle-crash-injury-severity-nass-cds-2020 -->

<!-- package-hardening-status:start -->
## Package Hardening Status

Generated: 2026-05-21 20:19:00 AEST

- Pipeline: `UPLOADED`
- Sidecars added/updated: `PACKAGE_STATUS.md`, `PACKAGE_MANIFEST.csv`, `LICENSE_STATUS.md`.
- Paper reference copies are for local audit convenience and are not public-upload assets without rights review.
- Final GitHub upload should use the manifest include statuses and the license-status note.
<!-- package-hardening-status:end -->
