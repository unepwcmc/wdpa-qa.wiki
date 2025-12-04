Description of QA checks
This is a list describing all QA checks that are included in RAMBO.

Note: the checks have different names in the Excel file than in the quality assurance script (qa.py). The overview below shows both the name of the check as used in the Excel file, and the name of function in the script.

duplicate_wdpa_pid
Script function name: duplicate_wdpa_pid
Duplicate WDPA_PIDs present. WDPA_PIDs must be unique throughout the entire WDPA.

tiny_rep_area
Script function name: area_invalid_rep_area
The REP_AREA is smaller than 0.0001 km² (100 m²). This only requires a check, as the is the protected area could be extremely small.

zero_rep_m_area_marine12
Script function name: area_invalid_rep_m_area_marine12
MARINE = 1 or 2, but REP_M_AREA is smaller than or equal to 0. This only requires a check, as REP_M_AREA could be 0 due to the way data providers share their information.

ivd_rep_m_area_gt_rep_area
Script function name: area_invalid_rep_m_area_rep_area
REP_M_AREA is greater than REP_AREA. REP_M_AREA can only be equal to or smaller than REP_AREA.

ivd_no_tk_area_gt_rep_m_area
Script function name: area_invalid_no_tk_area_rep_m_area
NO_TK_AREA is larger than REP_M_AREA. NO_TK_AREA can only be equal to or smaller than REP_M_AREA.

ivd_no_tk_area_rep_m_area
Script function name: invalid_no_take_no_tk_area_rep_m_area
NO_TAKE value is 'All', but NO_TK_AREA is not the same value as REP_M_AREA.

ivd_int_crit_desig_eng_other
Script function name: invalid_int_crit_desig_eng_other
DESIG_ENG is neither 'Ramsar Site, Wetland of International Importance', nor 'World Heritage Site (natural or mixed)', and the INT_CRIT is not the accepted value 'Not Applicable'.

Note: 'Not Applicable' is the only accepted value if DESIG_ENG is not 'Ramsar Site, Wetland of International Importance' or 'World Heritage Site (natural or mixed)'.

ivd_desig_eng_iucn_cat_other
Script function name: invalid_desig_eng_iucn_cat_other
DESIG_ENG is neither 'UNESCO-MAB Biosphere Reserve' nor 'World Heritage Site (natural or mixed)', and the IUCN_CAT is not any of the following accepted values:

Ia
Ib
II
III
IV
V
VI
Not Reported
Not Assigned
Note: 'Not Applicable' is only accepted if DESIG_ENG is 'UNESCO-MAB Biosphere Reserve' or 'World Heritage Site (natural or mixed)'.

dif_name_same_id
Script function name: inconsistent_name_same_wdpaid
Inconsistencies in the NAME field for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in NAME per parcel (WDPA_PID).

dif_orig_name_same_id
Script function name: inconsistent_orig_name_same_wdpaid
Inconsistencies in the ORIG_NAME field for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in ORIG_NAME per parcel (WDPA_PID).

ivd_dif_desig_same_id
Script function name: inconsistent_desig_same_wdpaid
Inconsistencies in the DESIG field for WDPA_PIDs with the same WDPAID. It must be one protected area (and WDPAID) per designation. WDPA_PIDs with the same WDPAID (i.e. parcels) cannot have different designations.

ivd_dif_desig_eng_same_id
Script function name: inconsistent_desig_eng_same_wdpaid
Inconsistencies in the DESIG_ENG field for WDPA_PIDs with the same WDPAID. It must be one protected area (and WDPAID) per designation. WDPA_PIDs with the same WDPAID cannot have different designations.

dif_desig_type_same_id
Script function name: inconsistent_desig_type_same_wdpaid
Inconsistencies in DESIG_TYPE for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in DESIG_TYPE per parcel (WDPA_PID).

dif_int_crit_same_id
Script function name: inconsistent_int_crit_same_wdpaid
Inconsistencies in INT_CRIT for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in INT_CRIT per parcel (WDPA_PID).

dif_no_take_same_id
Script function name: inconsistent_no_take_same_wdpaid
Inconsistencies in NO_TAKE for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in NO_TAKE per parcel (WDPA_PID).

dif_status_same_id
Script function name: inconsistent_status_same_wdpaid
Inconsistencies in STATUS for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in STATUS per parcel (WDPA_PID).

dif_status_yr_same_id
Script function name: inconsistent_status_yr_same_wdpaid
Inconsistencies in STATUS_YR for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in STATUS_YR per parcel (WDPA_PID).

dif_gov_type_same_id
Script function name: inconsistent_gov_type_same_wdpaid
Inconsistencies in GOV_TYPE for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in GOV_TYPE per parcel (WDPA_PID).

dif_own_type_same_id
Script function name: inconsistent_own_type_same_wdpaid
Inconsistencies in OWN_TYPE for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in OWN_TYPE per parcel (WDPA_PID).

dif_mang_auth_same_id
Script function name: inconsistent_mang_auth_same_wdpaid
Inconsistencies in MANG_AUTH for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in MANG_AUTH per parcel (WDPA_PID).

dif_mang_plan_same_id
Script function name: inconsistent_mang_plan_same_wdpaid
Inconsistencies in MANG_PLAN for WDPA_PIDs with the same WDPAID. This only requires a check as the same protected area (WDPAID) is allowed to have a different value in MANG_PLAN per parcel (WDPA_PID).

ivd_dif_verif_same_id
Script function name: inconsistent_verif_same_wdpaid
Inconsistencies in VERIF for WDPA_PIDs with the same WDPAID. The same protected area (WDPAID) cannot have a different value in VERIF per parcel (WDPA_PID).

ivd_dif_metadataid_same_id
Script function name: inconsistent_metadataid_same_wdpaid
Inconsistencies in METADATAID for WDPA_PIDs with the same WDPAID. The same protected area (WDPAID) cannot have a different value in METADATAID per parcel (WDPA_PID).

ivd_dif_sub_loc_same_id
Script function name: inconsistent_sub_loc_same_wdpaid
Inconsistencies in SUB_LOC for WDPA_PIDs with the same WDPAID. The same protected area (WDPAID) cannot have a different value in SUB_LOC per parcel (WDPA_PID).

ivd_dif_parent_iso3_same_id
Script function name: inconsistent_parent_iso3_same_wdpaid
Inconsistencies in PARENT_ISO3 for WDPA_PIDs with the same WDPAID. The same protected area (WDPAID) cannot have a different value in PARENT_ISO3 per parcel (WDPA_PID).

ivd_dif_iso3_same_id
Script function name: inconsistent_iso3_same_wdpaid
Inconsistencies in ISO3 for WDPA_PIDs with the same WDPAID. The same protected area (WDPAID) cannot have a different value in ISO3 per parcel (WDPA_PID).

ivd_pa_def
Script function name: invalid_pa_def
PA_DEF is unequal to 1, which is the only accepted value.

ivd_desig_eng_international
Script function name: invalid_desig_eng_international
DESIG_TYPE is 'International', but DESIG_ENG is not any of the following accepted values for International sites:

Ramsar Site, Wetland of International Importance
UNESCO-MAB Biosphere Reserve
World Heritage Site (natural or mixed)
ivd_desig_type_international
Script function name: invalid_desig_type_international
DESIG_TYPE is not 'International', but DESIG_ENG is any of the following accepted values for International sites:

Ramsar Site, Wetland of International Importance
UNESCO-MAB Biosphere Reserve
World Heritage Site (natural or mixed)
ivd_desig_eng_regional
Script function name: invalid_desig_eng_regional
DESIG_TYPE is 'Regional', but DESIG_ENG is not any of the following accepted values for Regional sites:

Baltic Sea Protected Area (HELCOM)
Specially Protected Area (Cartagena Convention)
Marine Protected Area (CCAMLR)
Marine Protected Area (OSPAR)
Site of Community Importance (Habitats Directive)
Special Protection Area (Birds Directive)
Specially Protected Areas of Mediterranean Importance (Barcelona Convention)
ivd_desig_type_regional
Script function name: invalid_desig_type_regional
DESIG_TYPE is not 'Regional', but DESIG_ENG is any of the following accepted values for Regional sites:

Baltic Sea Protected Area (HELCOM)
Specially Protected Area (Cartagena Convention)
Marine Protected Area (CCAMLR)
Marine Protected Area (OSPAR)
Site of Community Importance (Habitats Directive)
Special Protection Area (Birds Directive)
Specially Protected Areas of Mediterranean Importance (Barcelona Convention)
ivd_int_crit
Script function name: invalid_int_crit_desig_eng_ramsar_whs
DESIG_ENG is 'Ramsar Site, Wetland of International Importance' or 'World Heritage Site (natural or mixed)', but INT_CRIT is not one of the accepted values (>1000 possible values), which is any combination of the following:

(i)
(ii)
(iii)
(iv)
(v)
(vi)
(vii)
(viii)
(ix)
(x)
Note: combinations of accepted values should not contain any symbols (e.g. commas) or spaces in between them.

Example

Accepted format: (i)(ii)(vi)

Not accepted: (i) (ii) (vi)

Not accepted: (i),(ii),(vi)

Not accepted: (i);(ii);(vi)

Etc.

ivd_desig_type
Script function name: invalid_desig_type
DESIG_TYPE is not any of the following accepted values:

National
Regional
International
Not Applicable
ivd_iucn_cat
Script function name: invalid_iucn_cat
IUCN_CAT is not any of the following accepted values:

Ia
Ib
II
III
IV
V
VI
Not Reported
Not Applicable
Not Assigned
ivd_iucn_cat_unesco_whs
Script function name: invalid_iucn_cat_unesco_whs
DESIG_ENG is 'UNESCO-MAB Biosphere Reserve' or 'World Heritage Site (natural or mixed)', but IUCN_CAT is a different value than 'Not Applicable'.

ivd_marine
Script function name: invalid_marine
MARINE is unequal to 0, 1, or 2

Note: datatype for field MARINE is string.

check_no_take_marine0
Script function name: invalid_no_take_marine0
MARINE = 0, but NO_TAKE is a different value than 'Not Applicable'.

I.e. terrestrial protected areas (MARINE = 0) have a NO_TAKE other than 'Not Applicable'.

ivd_no_take_marine12
Script function name: invalid_no_take_marine12
MARINE = 1 or 2, but NO_TAKE is not any of the following accepted values:

All
Part
None
Not Reported
check_no_tk_area_marine0
Script function name: invalid_no_tk_area_marine
MARINE = 0, but NO_TK_AREA is unequal to 0.

I.e. terrestrial protected areas (MARINE = 0) have a NO_TK_AREA other than 0.

ivd_no_tk_area_no_take
Script function name: invalid_no_tk_area_no_take
NO_TK_AREA is unequal to 0 while NO_TAKE is 'Not Applicable'.

ivd_status
Script function name: invalid_status
STATUS is not any of the following accepted values:

Proposed
Inscribed
Adopted
Designated
Established
ivd_status_yr
Script function name: invalid_status_yr
STATUS_YR is invalid. It can only be between 1750 and present year, or the value of 0 (if the year is not reported).

ivd_gov_type
Script function name: invalid_gov_type
GOV_TYPE is not any of the following accepted values:

Federal or national ministry or agency
Sub-national ministry or agency
Government-delegated management
Transboundary governance
Collaborative governance
Joint governance
Individual landowners
Non-profit organisations
For-profit organisations
Indigenous peoples
Local communities
Not Reported
ivd_own_type
Script function name: invalid_own_type
OWN_TYPE is not any of the following accepted values:

State
Communal
Individual landowners
For-profit organisations
Non-profit organisations
Joint ownership
Multiple ownership
Contested
Not Reported
ivd_verif
Script function name: invalid_verif
VERIF is not any of the following accepted values:

State Verified
Expert Verified
Not Reported
check_parent_iso3
Script function name: invalid_parent_iso3
PARENT_ISO3 is not any of the accepted ISO3 values, or 'ABNJ'.

The accepted values are obtained from a .csv file located on a GitHub repository (latest update: 19 March 2019):

https://raw.githubusercontent.com/lukes/ISO-3166-Countries-with-Regional-Codes/master/all/all.csv

Link to the repository:

https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes/blob/master/all/all.csv

Note: this list is updated periodically. Please check with the WDPA and/or data manager to make sure you are using the most up to date list.

check_iso3
Script function name: invalid_parent_iso3
ISO3 is not any of the accepted ISO3 values, or 'ABNJ'. For accepted ISO3 values, see 'check_parent_iso3' above.

ivd_status_desig_type
Script function name: invalid_status_desig_type
DESIG_TYPE is 'Not Applicable', but STATUS is not 'Established'.

ivd_character_name
Script function name: forbidden_character_name
Forbidden characters present in NAME.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

ivd_character_orig_name
Script function name: forbidden_character_orig_name
Forbidden characters present in ORIG_NAME.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

ivd_character_desig
Script function name: forbidden_character_desig
Forbidden characters present in DESIG.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

ivd_character_desig_eng
Script function name: forbidden_character_desig_eng
Forbidden characters present in DESIG_ENG.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

ivd_character_mang_auth
Script function name: forbidden_character_mang_auth
Forbidden characters present in MANG_AUTH.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

ivd_character_mang_plan
Script function name: forbidden_character_mang_plan
Forbidden characters present in MANG_PLAN.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

ivd_character_sub_loc
Script function name: forbidden_character_sub_loc
Forbidden characters present in SUB_LOC.

Forbidden characters:

<
>
?
*
\r (new-line character)
\n (new-line character)
Note: if a WPDA_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

nan_present_name
Scipt function name: nan_present_name

NaN / NA present in NAME. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

nan_present_orig_name
Script function name: nan_present_orig_name
NaN / NA present in ORIG_NAME. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

nan_present_desig
Script function name: nan_present_desig
NaN / NA present in DESIG. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

nan_present_desig_eng
Script function name: nan_present_desig_eng
NaN / NA present in DESIG_ENG. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

nan_present_mang_auth
Script function name: nan_present_mang_auth
NaN / NA present in MANG_AUTH. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

nan_present_mang_plan
Script function name: nan_present_mang_plan
NaN / NA present in MANG_PLAN. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

nan_present_sub_loc
Script function name: nan_present_sub_loc
NaN / NA present in SUB_LOC. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

gis_area_gt_rep_area
Script function name: area_invalid_too_large_gis
GIS_AREA is too large compared to REP_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

WDPA_PIDs will be picked up if they comply with two rules:

The absolute difference between the two areas is greater than 50 km².
The proportion of GIS_AREA compared to REP_AREA falls outside of a distribution calculated.
This distribution is produced by calculating the following for each WDPA_PID in the WDPA:

(REP_AREA + GIS_AREA) / REP_AREA
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if REP_AREA is 0) or smaller than 0 (e.g. if REP_AREA is negative), then these WDPA_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:

mean + 2 * standard deviation
If the product of (REP_AREA + GIS_AREA) / REP_AREA is larger than this maximum, the WDPA_PID will be output as an error.

rep_area_gt_gis_area
Script function name: area_invalid_too_large_rep
REP_AREA is too large compared to GIS_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

WDPA_PIDs will be picked up if they comply with two rules:

The absolute difference between the two areas is greater than 50 km².
The proportion of REP_AREA compared to GIS_AREA falls outside of a distribution calculated.
This distribution is produced by calculating the following for each WDPA_PID in the WDPA:

(REP_AREA + GIS_AREA) / GIS_AREA
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if GIS_AREA is 0) or smaller than 0 (e.g. if GIS_AREA is negative), then these WDPA_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:

mean + 2 * standard deviation
If the product of (REP_AREA + GIS_AREA) / GIS_AREA is larger than this maximum, the WDPA_PID will be output as an error.

gis_m_area_gt_rep_m_area
Script function name: area_invalid_too_large_gis_m
GIS_M_AREA is too large compared to REP_M_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

WDPA_PIDs will be picked up if they comply with two rules:

The absolute difference between the two areas is greater than 50 km².
The proportion of GIS_M_AREA compared to REP_M_AREA falls outside of a distribution calculated.
This distribution is produced by calculating the following for each WDPA_PID in the WDPA:

(REP_M_AREA + GIS_M_AREA) / REP_M_AREA
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if REP_M_AREA is 0) or smaller than 0 (e.g. if REP_M_AREA is negative), then these WDPA_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:

mean + 2 * standard deviation
If the product of (REP_M_AREA + GIS_M_AREA) / REP_M_AREA is larger than this maximum, the WDPA_PID will be output as an error.

rep_m_area_gt_gis_m_area
Script function name: area_invalid_too_large_rep_m
REP_M_AREA is too large compared to GIS_M_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

WDPA_PIDs will be picked up if they comply with two rules:

The absolute difference between the two areas is greater than 50 km².
The proportion of REP_M_AREA compared to GIS_M_AREA falls outside of a distribution calculated.
This distribution is produced by calculating the following for each WDPA_PID in the WDPA:

(REP_M_AREA + GIS_M_AREA) / GIS_M_AREA
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if GIS_M_AREA is 0) or smaller than 0 (e.g. if GIS_M_AREA is negative), then these WDPA_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:

mean + 2 * standard deviation
If the product of (REP_M_AREA + GIS_M_AREA) / GIS_M_AREA is larger than this maximum, the WDPA_PID will be output as an error.

tiny_gis_area
Script function name: area_invalid_gis_area
The GIS_AREA is smaller than 0.0001 km² (100 m²). This only requires a check, as the is the protected area could be extremely small.

no_tk_area_gt_gis_m_area
Script function name: area_invalid_no_tk_area_gis_m_area
NO_TK_AREA is larger than GIS_M_AREA. The NO_TK_AREA can only be equal to or smaller than the GIS_M_AREA.

ivd_gis_m_area_gt_gis_area
Script function name: area_invalid_gis_m_area_gis_area
GIS_M_AREA is larger than GIS_AREA. The GIS_M_AREA can only be equal to or smaller than the GIS_AREA.

zero_gis_m_area_marine12
Script function name: area_invalid_gis_m_area_marine12
GIS_M_AREA is smaller than or equal to 0 while MARINE = 1 or 2.

ivd_marine_designation
Script function name: area_invalid_marine
The MARINE value is incorrect based on GIS calculations.

This check produces two new columns. One column, named marine_GIS_proportion, is the product of the following calculation:

GIS_M_AREA / GIS_AREA
The second column, named marine_GIS_value, contains a value (0, 1, or 2) based on the official WDPA manual (v1.6) thresholds to designate the MARINE value, as stated below.

marine_GIS_value = 0 if:
GIS_M_AREA / GIS_AREA is smaller than or equal to 0.1

marine_GIS_value = 1 if:
GIS_M_AREA / GIS_AREA is larger than 0.1 but smaller than 0.9

marine_GIS_value = 2 if:
GIS_M_AREA / GIS_AREA is larger than or equal to 0.9

If the marine_GIS_value is unequal to the MARINE value, then this is an error.