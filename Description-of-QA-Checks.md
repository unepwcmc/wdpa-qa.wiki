# Description of QA checks
## This is a list describing all QA checks that are included in RAMBO.

### duplicate_site_pid
`Script function name: duplicate_site_pid`  
Duplicate SITE_PIDs present. SITE_PIDs must be unique throughout the entire WDPA.

***

### tiny_rep_area
`Script function name: area_invalid_rep_area`  
The REP_AREA is smaller than 0.0001 km² (100 m²). This only requires a check, as the is the protected area could be extremely small.

***

### zero_rep_m_area_realm12
`Script function name: area_invalid_rep_m_area_realm12`  
REALM = 1 or 2, but REP_M_AREA is smaller than or equal to 0. This only requires a check, as REP_M_AREA could be 0 due to the way data providers share their information.

***

### ivd_rep_m_area_gt_rep_area
`Script function name: area_invalid_rep_m_area_rep_area`  
REP_M_AREA is greater than REP_AREA. REP_M_AREA can only be equal to or smaller than REP_AREA.

***

### ivd_no_tk_area_gt_rep_m_area
`Script function name: area_invalid_no_tk_area_rep_m_area`  
NO_TK_AREA is larger than REP_M_AREA. NO_TK_AREA can only be equal to or smaller than REP_M_AREA.

***

### ivd_no_tk_area_rep_m_area
`Script function name: invalid_no_take_no_tk_area_rep_m_area`  
NO_TAKE value is `All`, but NO_TK_AREA is not the same value as REP_M_AREA.

***

### ivd_int_crit_desig_eng_other
`Script function name: invalid_int_crit_desig_eng_other`  
DESIG_ENG is neither 'Wetland of International Importance (Ramsar Site)', nor 'World Heritage Site (natural or mixed)', and the INT_CRIT is not the accepted value 'Not Applicable'.

Note: 'Not Applicable' is the only accepted value if DESIG_ENG is not 'Wetland of International Importance (Ramsar Site)' or 'World Heritage Site (natural or mixed)'.

***

### ivd_desig_eng_iucn_cat_other
`Script function name: invalid_desig_eng_iucn_cat_other`  
DESIG_ENG is neither 'UNESCO-MAB Biosphere Reserve' nor 'World Heritage Site (natural or mixed)', and the IUCN_CAT is not any of the following accepted values:

* Ia
* Ib
* II
* III
* IV
* V
* VI
* Not Reported
* Not Assigned
Note: 'Not Applicable' is only accepted if DESIG_ENG is 'UNESCO-MAB Biosphere Reserve' or 'World Heritage Site (natural or mixed)'.

***

### dif_name_same_id
`Script function name: inconsistent_name_same_site_id`  
Inconsistencies in the NAME field for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in NAME per parcel (SITE_PID).

***

### dif_orig_name_same_id
`Script function name: inconsistent_orig_name_same_site_id`  
Inconsistencies in the NAME field for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in NAME per parcel (SITE_PID).

***

### ivd_dif_desig_same_id
`Script function name: inconsistent_desig_same_site_id`  
Inconsistencies in the DESIG field for SITE_PIDs with the same SITE_ID. It must be one protected area (and SITE_ID) per designation. SITE_PIDs with the same SITE_ID (i.e. parcels) cannot have different designations.

***

### ivd_dif_desig_eng_same_id
`Script function name: inconsistent_desig_eng_same_site_id`  
Inconsistencies in the DESIG_ENG field for SITE_PIDs with the same SITE_ID. It must be one protected area (and SITE_ID) per designation. SITE_PIDs with the same SITE_ID cannot have different designations.

***

### dif_desig_type_same_id
`Script function name: inconsistent_desig_type_same_site_id`  
Inconsistencies in DESIG_TYPE for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in DESIG_TYPE per parcel (SITE_PID).

***

### dif_int_crit_same_id
`Script function name: inconsistent_int_crit_same_site_id`  
Inconsistencies in INT_CRIT for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in INT_CRIT per parcel (SITE_PID).

***

### dif_no_take_same_id
`Script function name: inconsistent_no_take_same_site_id`  
Inconsistencies in NO_TAKE for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in NO_TAKE per parcel (SITE_PID).

***

### dif_status_same_id
`Script function name: inconsistent_status_same_site_id`  
Inconsistencies in STATUS for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in STATUS per parcel (SITE_PID).

***

### dif_status_yr_same_id
`Script function name: inconsistent_status_yr_same_site_id`  
Inconsistencies in STATUS_YR for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in STATUS_YR per parcel (SITE_PID).

***

### dif_gov_type_same_id
`Script function name: inconsistent_gov_type_same_site_id`  
Inconsistencies in GOV_TYPE for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in GOV_TYPE per parcel (SITE_PID).

***

### dif_own_type_same_id
`Script function name: inconsistent_own_type_same_site_id`   
Inconsistencies in OWN_TYPE for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in OWN_TYPE per parcel (SITE_PID).

***

### dif_mang_auth_same_id
`Script function name: inconsistent_mang_auth_same_site_id`  
Inconsistencies in MANG_AUTH for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in MANG_AUTH per parcel (SITE_PID).

***

### dif_mang_plan_same_id
`Script function name: inconsistent_mang_plan_same_site_id`  
Inconsistencies in MANG_PLAN for SITE_PIDs with the same SITE_ID. This only requires a check as the same protected area (SITE_ID) is allowed to have a different value in MANG_PLAN per parcel (SITE_PID).

***

### ivd_dif_verif_same_id
`Script function name: inconsistent_verif_same_site_id`  
Inconsistencies in VERIF for SITE_PIDs with the same SITE_ID. The same protected area (SITE_ID) cannot have a different value in VERIF per parcel (SITE_PID).

***

### ivd_dif_metadataid_same_id
`Script function name: inconsistent_metadataid_same_site_id`  
Inconsistencies in METADATAID for SITE_PIDs with the same SITE_ID. The same protected area (SITE_ID) cannot have a different value in METADATAID per parcel (SITE_PID).

***

### ivd_dif_sub_loc_same_id
`Script function name: inconsistent_sub_loc_same_site_id`  
Inconsistencies in SUB_LOC for SITE_PIDs with the same SITE_ID. The same protected area (SITE_ID) cannot have a different value in SUB_LOC per parcel (SITE_PID).

***

### ivd_dif_prnt_iso3_same_id
`Script function name: inconsistent_prnt_iso3_same_site_id`  
Inconsistencies in PRNT_ISO3 for SITE_PIDs with the same SITE_ID. The same protected area (SITE_ID) cannot have a different value in PRNT_ISO3 per parcel (SITE_PID).

***

### ivd_dif_iso3_same_id
`Script function name: inconsistent_iso3_same_site_id`  
Inconsistencies in ISO3 for SITE_PIDs with the same SITE_ID. The same protected area (SITE_ID) cannot have a different value in ISO3 per parcel (SITE_PID).

***

### ivd_site_type
`Script function name: invalid_site_type`  
SITE_TYPE is unequal to PA or OECM.

***

### ivd_desig_eng_international
`Script function name: invalid_desig_eng_international`  
DESIG_TYPE is 'International', but DESIG_ENG is not any of the following accepted values for International sites:  
* Wetland of International Importance (Ramsar Site)
* UNESCO-MAB Biosphere Reserve
* World Heritage Site (natural or mixed)

***

### ivd_desig_type_international
`Script function name: invalid_desig_type_international`  
DESIG_TYPE is not 'International', but DESIG_ENG is any of the following accepted values for International sites:  
* Wetland of International Importance (Ramsar Site)
* UNESCO-MAB Biosphere Reserve
* World Heritage Site (natural or mixed)

***

### ivd_desig_eng_regional
`Script function name: invalid_desig_eng_regional`  
DESIG_TYPE is 'Regional', but DESIG_ENG is not any of the following accepted values for Regional sites:  
* Baltic Sea Protected Area (HELCOM)
* Specially Protected Area (Cartagena Convention)
* Realm Protected Area (CCAMLR)
* Realm Protected Area (OSPAR)
* Site of Community Importance (Habitats Directive)
* Special Protection Area (Birds Directive)
* Specially Protected Areas of Mediterranean Importance (Barcelona Convention)
* OECM
* Emerald Network
* Special Areas of Conservation (Habitats Directive)

***

### ivd_desig_type_regional
`Script function name: invalid_desig_type_regional`  
DESIG_TYPE is not 'Regional', but DESIG_ENG is any of the following accepted values for Regional sites:  
* Baltic Sea Protected Area (HELCOM)
* Specially Protected Area (Cartagena Convention)
* Realm Protected Area (CCAMLR)
* Realm Protected Area (OSPAR)
* Site of Community Importance (Habitats Directive)
* Special Protection Area (Birds Directive)
* Specially Protected Areas of Mediterranean Importance (Barcelona Convention)
* Emerald Network
* Special Areas of Conservation (Habitats Directive)

***

### ivd_int_crit
`Script function name: invalid_int_crit_desig_eng_ramsar_whs`  
DESIG_ENG is 'Wetland of International Importance (Ramsar Site)' or 'World Heritage Site (natural or mixed)', but INT_CRIT is not one of the accepted values (>1000 possible values), which is any combination of the following:  
* (i)
* (ii)
* (iii)
* (iv)
* (v)
* (vi)
* (vii)
* (viii)
* (ix)
* (x)
Note: accepted values should be separated by a ';' with no spaces and should be in numerical order

_Example_:

Accepted format: (i);(ii);(vi)

Not accepted: (i) (ii) (vi)

Not accepted: (i),(ii),(vi)

Not accepted: (i);(iv);(ii)

***

### ivd_desig_type
`Script function name: invalid_desig_type`  
DESIG_TYPE is not any of the following accepted values:  
* National
* Regional
* International
* Not Applicable

***

### ivd_iucn_cat
`Script function name: invalid_iucn_cat`  
IUCN_CAT is not any of the following accepted values:  
* Ia
* Ib
* II
* III
* IV
* V
* VI
* Not Reported
* Not Applicable
* Not Assigned

***

### ivd_iucn_cat_unesco_whs
`Script function name: invalid_iucn_cat_unesco_whs`  
DESIG_ENG is 'UNESCO-MAB Biosphere Reserve' or 'World Heritage Site (natural or mixed)', but IUCN_CAT is a different value than 'Not Applicable'.

***

###ivd_realm
`Script function name: invalid_realm`  
REALM is unequal to Terrestrial, Coastal, or Marine

***

### check_no_take_marine0
`Script function name: invalid_no_take_realm0`  
REALM = Terrestrial, but NO_TAKE is not any of the following accepted values:  
* All
* Part
* None
* Not Applicable

***

### ivd_no_take_realm12
`Script function name: invalid_no_take_realm12`  
REALM = Coastal or Marine, but NO_TAKE is not any of the following accepted values:   
* All
* Part
* None
* Not Reported

***

### check_no_tk_area_realm0
`Script function name: invalid_no_tk_area_realm0`  
REALM = Terrestrial, but NO_TK_AREA is unequal to 0.

***

### ivd_no_tk_area_no_take
`Script function name: invalid_no_tk_area_no_take`  
NO_TK_AREA is unequal to 0 while NO_TAKE is 'Not Applicable'.

***

### ivd_status
`Script function name: invalid_status`   
STATUS is not any of the following accepted values:  
* Proposed
* Inscribed
* Adopted
* Designated
* Established

Inscribed is allowed only for sites where DESIG_ENG is 'World Heritage Site (natural or mixed)' or 'World Heritage Site(cultural)'
Adopted is allowed only for sites where DESIG_ENG is 'Specially Protected Areas of Mediterranean Importance (Barcelona Convention)'

***

### ivd_status_yr
`Script function name: invalid_status_yr`  
STATUS_YR is invalid. It can only be between 1750 and present year, or the value of 0 (if the year is not reported).

***

### ivd_gov_type
`Script function name: invalid_gov_type`  
GOV_TYPE is not any of the following accepted values:  
* Federal or national ministry or agency
* Sub-national ministry or agency
* Government-delegated management
* Transboundary governance
* Collaborative governance
* Joint governance
* Individual landowners
* Non-profit organisations
* For-profit organisations
* Indigenous Peoples
* Local communities
* Not Reported

***

### ivd_govsubtype_shared
`Script function name: invalid_govsubtype_shared`  
GOVSUBTYPE is not one of the following accepted values when GOV_TYPE is 'Joint governance' or 'Collaborative governance':  
* Federal or national ministry or agency
* Sub-national ministry or agency
* Government-delegated management
* Individual landowners
* Non-profit organisations
* For-profit organisations
* Indigenous peoples
* Local communities
* Not Reported

***

### ivd_govsubtype_notshared
`Script function name: invalid_govsubtype_notshared`  
GOVSUBTYPE must be 'Not Applicable' when GOV_TYPE is not 'Joint governance' or 'Collaborative governance'

***

### ivd_own_type
`Script function name: invalid_own_type`  
OWN_TYPE is not any of the following accepted values:  
* State
* Communal
* Individual landowners
* For-profit organisations
* Non-profit organisations
* Indigenous Peoples
* Joint ownership
* Multiple ownership
* Contested
* Not Reported
* Not Applicable

***
### ivd_own_type_abnj
`Script function name: invalid_own_type_abnj`  
OWN_TYPE must be 'Not Applicable' when ISO3 is 'ABNJ'

***

### ivd_own_subtype_shared
`Script function name: invalid_ownsubtype_shared`  
OWNSUBTYPE is not one of the following accepted values when OWN_TYPE is 'Joint governance' or 'Collaborative governance' or 'Contested':  
* State
* Communal
* Individual landowners
* For-profit organisations
* Non-profit organisations
* Indigenous Peoples
* Not Reported

***

### ivd_ownsubtype_notshared
`Script function name: invalid_ownsubtype_notshared`  
OWNSUBTYPE must be 'Not Applicable' when OWN_TYPE is not 'Joint governance' or 'Collaborative governance' or 'Contested'

***

### ivd_verif
`Script function name: invalid_verif` 
VERIF is not any of the following accepted values:   
* State Verified
* Expert Verified
* Not Reported

***

### check_prnt_iso3
'Script function name: invalid_prnt_iso3'  
PRNT_ISO3 is not any of the accepted ISO3 values, or 'ABNJ'.

The accepted values are obtained from a .csv file located on a GitHub repository (latest update: 19 March 2019):  
https://raw.githubusercontent.com/lukes/ISO-3166-Countries-with-Regional-Codes/master/all/all.csv

Link to the repository:  
https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes/blob/master/all/all.csv

Note: this list is updated periodically. Please check with the WDPCA and/or data manager to make sure you are using the most up to date list.

***

### check_iso3
`Script function name: invalid_prnt_iso3`  
ISO3 is not any of the accepted ISO3 values, or 'ABNJ'. For accepted ISO3 values, see 'check_prnt_iso3' above.

***

### ivd_status_desig_type
`Script function name: invalid_status_desig_type`  
DESIG_TYPE is 'Not Applicable', but STATUS is not 'Established'.

***

### ivd_character_desig
`Script function name: forbidden_character_desig`  
Forbidden characters present in DESIG.

Forbidden characters:  
* `<`
* `>`
* `?`
* `*`
* `\r (new-line character)`
* `\n (new-line character)`  
Note: if a SITE_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

***

### ivd_character_desig_eng
`Script function name: forbidden_character_desig_eng`  
Forbidden characters present in DESIG_ENG.

Forbidden characters:  
* `<`
* `>`
* `?`
* `*`
* `\r (new-line character)`
* `\n (new-line character)`  
Note: if a SITE_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

***

### ivd_character_mang_auth
`Script function name: forbidden_character_mang_auth`  
Forbidden characters present in MANG_AUTH.

Forbidden characters:  
* `<`
* `>`
* `?`
* `*`
* `\r (new-line character)`
* `\n (new-line character)`  
Note: if a SITE_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell's value when you explore this in ArcGIS Pro, or they break up a value in two lines.

***

### ivd_character_mang_plan
`Script function name: forbidden_character_mang_plan`  
Forbidden characters present in MANG_PLAN.

Forbidden characters:  
* `<`
* `>`
* `?`
* `*`
* `\r (new-line character)`
* `\n (new-line character)`  
Note: if a SITE_PID has been flagged but you cannot see anything wrong, it is most likely a new-line character error. Double click on the cell in ArcGIS Pro to see (they do not consistently appear in Excel). The new-line characters appear as one or multiple empty white lines below or above the cell`s value when you explore this in ArcGIS Pro, or they break up a value in two lines.

***

### ivd_nan_present_name_eng
`Script function name: ivd_nan_present_name_eng`  

NaN / NA present in NAME. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

***

### ivd_nan_present_name
`Script function name: nan_present_name`  
NaN / NA present in ORIG_NAME. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

***

### ivd_nan_present_desig
`Script function name: ivd_nan_present_desig`  
NaN / NA present in DESIG. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

***

### ivd_nan_present_desig_eng
'Script function name: ivd_nan_present_desig_eng'  
NaN / NA present in DESIG_ENG. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

***

### ivd_nan_present_mang_auth
`Script function name: ivd_nan_present_mang_auth`  
NaN / NA present in MANG_AUTH. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

***

### ivd_nan_present_mang_plan
`Script function name: ivd_nan_present_mang_plan`  
NaN / NA present in MANG_PLAN. These values are 'Not a Number' and could be the result of a range of errors or a calculation such as division by 0.

***

### gis_area_gt_rep_area
`Script function name: area_invalid_too_large_gis`   
GIS_AREA is too large compared to REP_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

SITE_PIDs will be picked up if they comply with two rules:  
1. The absolute difference between the two areas is greater than 50 km².
1. The proportion of GIS_AREA compared to REP_AREA falls outside of a distribution calculated.  

This distribution is produced by calculating the following for each SITE_PID in the WDPA:
`(REP_AREA + GIS_AREA) / REP_AREA`
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if REP_AREA is 0) or smaller than 0 (e.g. if REP_AREA is negative), then these SITE_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:  
`mean + 2 * standard deviation`

If the product of (REP_AREA + GIS_AREA) / REP_AREA is larger than this maximum, the SITE_PID will be output as an error.

***

### rep_area_gt_gis_area
`Script function name: area_invalid_too_large_rep`  
REP_AREA is too large compared to GIS_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

SITE_PIDs will be picked up if they comply with two rules:  
1. The absolute difference between the two areas is greater than 50 km².
1. The proportion of REP_AREA compared to GIS_AREA falls outside of a distribution calculated.

This distribution is produced by calculating the following for each SITE_PID in the WDPCA:

`(REP_AREA + GIS_AREA) / GIS_AREA`
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if GIS_AREA is 0) or smaller than 0 (e.g. if GIS_AREA is negative), then these SITE_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:  
`mean + 2 * standard deviation`

If the product of (REP_AREA + GIS_AREA) / GIS_AREA is larger than this maximum, the SITE_PID will be output as an error.

***

### gis_m_area_gt_rep_m_area
`Script function name: area_invalid_too_large_gis_m`  
GIS_M_AREA is too large compared to REP_M_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

SITE_PIDs will be picked up if they comply with two rules:  
1. The absolute difference between the two areas is greater than 50 km².
1. The proportion of GIS_M_AREA compared to REP_M_AREA falls outside of a distribution calculated.
This distribution is produced by calculating the following for each SITE_PID in the WDPCA:  
`(REP_M_AREA + GIS_M_AREA) / REP_M_AREA`
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if REP_M_AREA is 0) or smaller than 0 (e.g. if REP_M_AREA is negative), then these SITE_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:  
`mean + 2 * standard deviation`
If the product of (REP_M_AREA + GIS_M_AREA) / REP_M_AREA is larger than this maximum, the SITE_PID will be output as an error.

***

### rep_m_area_gt_gis_m_area
`Script function name: area_invalid_too_large_rep_m`  
REP_M_AREA is too large compared to GIS_M_AREA. This may not be an error and can just be attributed to a lack of reporting from the data provider.

SITE_PIDs will be picked up if they comply with two rules:  
1. The absolute difference between the two areas is greater than 50 km².
1. The proportion of REP_M_AREA compared to GIS_M_AREA falls outside of a distribution calculated.
This distribution is produced by calculating the following for each SITE_PID in the WDPCA:  
`(REP_M_AREA + GIS_M_AREA) / GIS_M_AREA`
Then, the mean and standard deviation of this distribution is calculated. However, if the product of this calculation is larger than 100 (e.g. if GIS_M_AREA is 0) or smaller than 0 (e.g. if GIS_M_AREA is negative), then these SITE_PIDs are left out to calculate the mean and standard deviation.

Subsequently, the maximum accepted value is calculated as per the following:  
`mean + 2 * standard deviation`
If the product of (REP_M_AREA + GIS_M_AREA) / GIS_M_AREA is larger than this maximum, the SITE_PID will be output as an error.

***

### tiny_gis_area
`Script function name: area_invalid_gis_area`  
The GIS_AREA is smaller than 0.0001 km² (100 m²). This only requires a check, as the protected area could be extremely small.

***

### no_tk_area_gt_gis_m_area
`Script function name: area_invalid_no_tk_area_gis_m_area`  
NO_TK_AREA is larger than GIS_M_AREA. The NO_TK_AREA can only be equal to or smaller than the GIS_M_AREA.

***

### ivd_gis_m_area_gt_gis_area
`Script function name: area_invalid_gis_m_area_gis_area`  
GIS_M_AREA is larger than GIS_AREA. The GIS_M_AREA can only be equal to or smaller than the GIS_AREA.

***

### zero_gis_m_area_realm12
`Script function name: area_invalid_gis_m_area_realm12`  
GIS_M_AREA is smaller than or equal to 0 while REALM = 1 or 2.

***

### ivd_realm_designation
`Script function name: area_invalid_realm`  
The REALM value is incorrect based on GIS calculations.

This check produces two new columns. One column, named realm_GIS_proportion, is the product of the following calculation:  
`GIS_M_AREA / GIS_AREA`

The second column, named realm_GIS_value, contains a value (Terrestrial, Coastal, or Marine) based on the official WDPCA manual thresholds to designate the REALM value, as stated below.

realm_GIS_value = Terrestrial if:  
`GIS_M_AREA / GIS_AREA` is smaller than or equal to 0.1

realm_GIS_value = Coastal if:  
`GIS_M_AREA / GIS_AREA` is larger than 0.1 but smaller than 0.9

realm_GIS_value = Marine if:  
`GIS_M_AREA / GIS_AREA` is larger than or equal to 0.9

If the realm_GIS_value is unequal to the REALM value, then this is an error.

***

### ivd_oecm_asmt_oecm
`Script function name: invalid_oecm_asmt_oecm`  
OECM_ASMT is not one of the following allowed values when SITE_TYPE is 'OECM':  
* IUCN WCPA Tool 2023
* IUCN WCPA Tool 2022
* Draft IUCN WCPA Tool (Pre-2022)
* FAO Handbook 2022
* CBD Criteria 2018
* National Approach
* Other Approach
* Combined Approaches
* Not Assessed
* Not Reported

***

### ivd_oecm_asmt_pa
`Script function name: invalid_oecm_asmt_pa`  
OECM_ASMT is not 'Not Applicable' when SITE_TYPE is 'PA'.

***

### ivd_inlnd_wtrs
`Script function name: invalid_inlnd_wtrs`  
INLND_WTRS is not one of the following accepted values when REALM is 'Terrestrial' or 'Coastal'.   
* Measures in place
* No measures in place
* Not Reported

***

### ivd_inlnd_wtrs_marine
`Script function name: invalid_inlnd_wtrs_marine`  
INLND_WTRS must be 'Not Applicable' when REALM is 'Marine'.

***

### excessive_vertices
`Script function name: excessive_vertices`  
Vertex count must be less than 50,000 per row. If this fails, geometry should be simplified where possible.

***