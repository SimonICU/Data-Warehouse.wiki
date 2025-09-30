### Tables

* MILL_DIR_ENCNTR_LOC_HIST has the data (LOC_BED_CD, LOC_BUILDING_CD, LOC_NURSE_UNIT - decoded using MILL_DIR_CODE_VALUE)
* MILL_DIR_ENCOUNTER to understand rest of encounter data e.g. ENCNTR_TYPE_CD 309308 is Inpatient. ENCOUNTER_STATUS_CD 854 is ACTIVE. See codes below

### Example SQL

This gives the current ACTIVE INPATIENT ENCOUNTERS ON 6A 

`SELECT` lochist.[ENCNTR_ID],person.[NAME_LAST],person.[NAME_FIRST],a.[DISPLAY] AS UNIT,b.[DISPLAY] AS BED,c.[DISPLAY] AS BUILDING
    
`FROM` [BH_DATAWAREHOUSE].[dbo].[MILL_DIR_ENCNTR_LOC_HIST] AS lochist 

`LEFT JOIN` [BH_DATAWAREHOUSE].[dbo].[MILL_DIR_ENCOUNTER] AS enc (NOLOCK) ON lochist.[ENCNTR_ID]=enc.[ENCNTR_ID]

`LEFT JOIN` [BH_DATAWAREHOUSE].[dbo].[MILL_DIR_CODE_VALUE] AS a (NOLOCK) ON lochist.[LOC_NURSE_UNIT_CD]=a.[CODE_VALUE]

`LEFT JOIN` [BH_DATAWAREHOUSE].[dbo].[MILL_DIR_CODE_VALUE] AS b (NOLOCK) ON lochist.[LOC_BED_CD]=b.[CODE_VALUE]

`LEFT JOIN` [BH_DATAWAREHOUSE].[dbo].[MILL_DIR_CODE_VALUE] AS c (NOLOCK) ON lochist.[LOC_BUILDING_CD]=c.[CODE_VALUE]

`LEFT JOIN `[BH_DATAWAREHOUSE].[dbo].[MILL_DIR_PERSON] AS person (NOLOCK) ON person.[PERSON_ID]=enc.[PERSON_ID]
 
`WHERE`  enc.[ENCNTR_STATUS_CD]=854 AND enc.[ENCNTR_TYPE_CD]=309308 AND a.[DISPLAY]='RNJ KGV 6A' AND GETDATE() BETWEEN lochist.[BEG_EFFECTIVE_DT_TM] AND lochist.[END_EFFECTIVE_DT_TM]

`ORDER BY` b.[DISPLAY]


### Encounter type codes

|ENCNTR_TYPE_CD|DISPLAY|
|------|------|
|3767802|Day Case Waiting List|
|3767804|Day Case|
|3767806|Outpatient Pre-Registration|
|108149060|Research|
|3767811|Regular Day Admission|
|3948149|Mortuary|
|0|NULL|
|309308|Inpatient|
|3767803|Outpatient Referral|
|23687414|Results Only|
|3768747|Direct Referral|
|3767812|Regular Night Admission|
|3767809|Day Care|
|3767801|Inpatient Waiting List|
|3767807|Emergency Department|
|3768748|Maternity|
|309309|Outpatient|
|3767808|Newborn|
|309313|Inpatient Pre-Admission|


### Encounter status codes

|ENCNTR_STATUS_CD|DISPLAY|
|------|------|
|856|Discharged|
|666807|Cancelled Pending Arrival|
|854|Active|
|666809|Rejected Pending Arrival|
|855|Cancelled|
|858|Preadmit|
|666808|Pending Arrival|



