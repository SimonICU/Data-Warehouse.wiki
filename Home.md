# MILL_DIR_CLINICAL_EVENT

This has pretty much every observation in. Table is massive. Not sure of indexing

SELECT```

PERSON_ID
,EVENT_CD
,UPDT_DT_TM
,START_DT_TM
,code.DISPLAY
,EVENT_TAG

FROM BH_Datawharehouse.[dbo].[MILL_DIR_CLINICAL EVENT] WITH (NOLOCK)
LEFT JOIN BH_Datawharehouse.[dbo].[MILL_DIR_CODE_VALUE] AS code ON EVENT_CD=CODE_VALUE

WHERE EVENT_CD in (.....)