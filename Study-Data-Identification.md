Our [[Data Naming Protocol]] outlines how data files should be unambiguously named after participants and sites are given identifiers. *This* document describes how, for our specific studies, we will generate new identifiers. 

## DTI Study 
Subject identifiers follow the format: 

> diagnosis code (`H` or `S`) + four digit number

For example, `H003` or `S080`. H = healthy control, S = schizophrenia. Historically there a few variations on this theme when the identifiers are written down:

 1. Identifiers may start with `06`, e.g. `06H003` or `06S080`. 
 2. Identifiers may end with `_2` to indicate a follow up scan. E.g. `H003_2` or even `06H008_2`. 

Nevertheless, ongoing, when we refer to a DTI subject identifier, we mean the four character code version (e.g. 'H003', 'S080', ...). 

### Study protocol changes, and interaction with the SPINS study

The DTI study has undergone several changes in protocol (**TODO:** ref study protocol documents). However, essentially there have been two phases, pre-SPINS and post-SPINS. In the pre-SPINS phase, all participants were given IDs as described above, and scanned at TGH and CAMH sites. Once the SPINS study started, all participants under 51 are *also* participants of SPINS, and so are given *both* a DTI and a SPINS identifier (and, they are acquired at CAMH under the MR unit study code SPIN1MR). Participants 51 and older are *only* part of the DTI study (and, acquired using the CAMH `DTI3MR` study code).

Participants that have had an baseline scan pre-SPINS (and so only have a DTI identifier) but then return for a follow-up scan are treated as described above (i.e. given a baseline SPINS identifier if they are under 51 years old, but also given a DTI identifier). 

Here's a table with some examples illustrating the above: 

| Age  | Subj | Scan Type | SPINS ID               | DTI ID               | 
|------|---------|-----------|------------------------|----------------------|
|  46  |    H240 | Baseline  | `SPN01_CMH_H240_01_01` | `DTI_CMH_H240_01_01` |
|  51  |    H240 | Followup | n/a                    | `DTI_CMH_H240_02_01` |
|  40  |    H107 | Baseline (pre-SPINS)    | n/a         | `DTI_CMH_H107_01_01` |
|  45  |    H107 | Followup (SPINS) | `SPN01_CMH_H107_01_01` | `DTI_CMH_H107_02_01` |

