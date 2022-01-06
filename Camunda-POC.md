### Stick session configuration for camunda webapp to work during scaling:

Ingress option:
[Rancher screenshot with ingress sticky session config](https://drive.google.com/file/d/1wppmDozBaFbIxaV0FxQ-7S33nBqWPa5v/view?usp=sharing)

Other option:
https://forum.camunda.org/t/unable-to-login-to-camunda-with-2-pods-2-container/25798/6


### Drop all Camunda tables

`select 'drop table ' || table_name || '; ' from user_tables`

**Note: You may need to reorder this:**

```
drop table ACT_HI_PROCINST; 
drop table ACT_HI_TASKINST; 
drop table ACT_GE_PROPERTY; 
drop table ACT_GE_SCHEMA_LOG; 
drop table ACT_HI_JOB_LOG; 
drop table ACT_RU_JOB; 
drop table ACT_RU_JOBDEF; 
drop table ACT_RE_DEPLOYMENT; 
drop table ACT_GE_BYTEARRAY; 
drop table ACT_RE_PROCDEF; 
drop table ACT_RE_DECISION_REQ_DEF; 
drop table ACT_RE_DECISION_DEF; 
drop table ACT_RU_AUTHORIZATION; 
drop table ACT_ID_USER; 
drop table ACT_ID_GROUP; 
drop table ACT_ID_MEMBERSHIP; 
drop table ACT_RU_FILTER; 
drop table ACT_HI_VARINST; 
drop table ACT_HI_DETAIL; 
drop table ACT_HI_IDENTITYLINK; 
drop table ACT_HI_DEC_OUT; 
drop table ACT_HI_DECINST; 
drop table ACT_HI_DEC_IN; 
drop table ACT_HI_ACTINST; 
drop table ACT_RU_EXECUTION; 
drop table ACT_RU_TASK; 
drop table ACT_RU_VARIABLE; 
drop table ACT_RU_IDENTITYLINK; 
drop table ACT_RU_METER_LOG; 
drop table ACT_RU_TASK_METER_LOG; 
drop table ACT_HI_OP_LOG; 
drop table ACT_HI_CASEACTINST; 
drop table ACT_HI_CASEINST; 
drop table ACT_RU_CASE_SENTRY_PART; 
drop table ACT_RU_CASE_EXECUTION; 
drop table ACT_RE_CASE_DEF; 
drop table ACT_ID_TENANT_MEMBER; 
drop table ACT_ID_TENANT; 
drop table ACT_ID_INFO; 
drop table ACT_HI_EXT_TASK_LOG; 
drop table ACT_HI_BATCH; 
drop table ACT_HI_INCIDENT; 
drop table ACT_HI_ATTACHMENT; 
drop table ACT_HI_COMMENT; 
drop table ACT_RU_BATCH; 
drop table ACT_RU_EXT_TASK; 
drop table ACT_RU_INCIDENT; 
drop table ACT_RU_EVENT_SUBSCR; 
drop table ACT_RE_CAMFORMDEF;
```