```sql
USE [OpenLDRReporting]
GO

SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE procedure [dbo].[sp_dash_getHIVVL](
@Province varchar(20)=NULL,
@District varchar(40)=NULL,
@Facility varchar(40)=NULL,
@StDate date = null,
@EDate date=null
)
as
BEGIN
	-- SET NOCOUNT ON added to prevent extra result sets from
	-- interfering with SELECT statements.
	SET NOCOUNT ON;
if @StDate is null 
set @StDate=DATEADD(MONTH, DATEDIFF(MONTH, 0, GETDATE())-1, 0) 
if @EDate is null 
set @EDate=DATEADD(MONTH, DATEDIFF(MONTH, -1, GETDATE())-1, -1) 
if @Province is null and @District is null and @Facility is null
With HIVVL as (
Select a.HealthCareAreaDesc Province, b.HealthCareAreaDesc District, f.Description Facility
,r.requestid LabID
,case r.HL7SexCode
when 'F' then 'Female'
when 'M' then 'Male'
when 'I' then 'Indeterminate'
when 'U' then 'Unknown'
else NULL
end Gender
,case 
	when r.AgeInYears=0 then '<01'
	when r.AgeInYears between 1 and 4 then '01-04'
	when r.AgeInYears between 5 and 9 then '05-09'
	when r.AgeInYears between 10 and 14 then '10-14'
	when r.AgeInYears between 15 and 19 then '15-19'
	when r.AgeInYears between 20 and 24 then '20-24'
	when r.AgeInYears between 25 and 49 then '25-49'
	when r.AgeInYears >=50 then '50+'
	else NULL
end AgeGroup
,r.AuthorisedDateTime TestedDate
,CASE WHEN (
				(
					(LimsRptResult in 
						('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')
					) OR 
					(isnumeric(LimsRptResult)=1 and cast(LimsRptResult as float)<1000)
				)) 
					THEN 1
			 else 0
	end
Suppressed,
datediff(dd,r.SpecimenDateTime,r.AuthorisedDateTime) TAT
 from

openldrdata.dbo.Requests r
inner join openldrdata.dbo.LabResults l
on r.RequestID=l.RequestID and r.OBRSetID=l.OBRSetID
left join openldrdict.dbo.Facilities f
on r.RequestingFacilityCode=f.FacilityCode
left join openldrdict.dbo.HealthcareAreas a
on concat(f.CountryCode,f.ProvinceCode)=a.HealthcareAreaCode
left join openldrdict.dbo.HealthcareAreas b
on concat(f.CountryCode,f.ProvinceCode,f.DistrictCode)=b.HealthcareAreaCode

where 

LIMSPanelCode='HIVVL'
and LIMSObservationCode in ('HIVVL','HIVVC')
and HL7ResultStatusCode='F'
and CASE WHEN (LimsRptResult IN 
				('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')) OR (isnumeric(LimsRptResult)=1) 
					THEN 1
			 WHEN LimsRptResult in ('INVAL','Please repeat','Insufficient serum received','Insufficient for further tests','Indeterminate','Haemolysed','FAIL','Absent','Haemolysed ++','Icteric ++++','INV','This result has been checked','to confirm patient identity.','Positive','Negative','No') then 0
	END=1
	)

Select  count(LabID) Tests
,sum(Suppressed) Suppressed
,count(LabID)-sum(suppressed) Unsuppressed
,cast(sum(suppressed) as float)/count(LabID) SuppressionRate
,AVG(TAT) AverageTAT
from HIVVL
where cast(TestedDate as date) between @StDate and @EDate

Else if @District is null and @Facility is null and @Province is not null

With HIVVL as (
Select a.HealthCareAreaDesc Province, b.HealthCareAreaDesc District, f.Description Facility
,r.requestid LabID
,case r.HL7SexCode
when 'F' then 'Female'
when 'M' then 'Male'
when 'I' then 'Indeterminate'
when 'U' then 'Unknown'
else NULL
end Gender
,case 
	when r.AgeInYears=0 then '<01'
	when r.AgeInYears between 1 and 4 then '01-04'
	when r.AgeInYears between 5 and 9 then '05-09'
	when r.AgeInYears between 10 and 14 then '10-14'
	when r.AgeInYears between 15 and 19 then '15-19'
	when r.AgeInYears between 20 and 24 then '20-24'
	when r.AgeInYears between 25 and 49 then '25-49'
	when r.AgeInYears >=50 then '50+'
	else NULL
end AgeGroup
,r.AuthorisedDateTime TestedDate
,CASE WHEN (
				(
					(LimsRptResult in 
						('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')
					) OR 
					(isnumeric(LimsRptResult)=1 and cast(LimsRptResult as float)<1000)
				)) 
					THEN 1
			 else 0
	end
Suppressed,
datediff(dd,r.SpecimenDateTime,r.AuthorisedDateTime) TAT
 from

openldrdata.dbo.Requests r
inner join openldrdata.dbo.LabResults l
on r.RequestID=l.RequestID and r.OBRSetID=l.OBRSetID
left join openldrdict.dbo.Facilities f
on r.RequestingFacilityCode=f.FacilityCode
left join openldrdict.dbo.HealthcareAreas a
on concat(f.CountryCode,f.ProvinceCode)=a.HealthcareAreaCode
left join openldrdict.dbo.HealthcareAreas b
on concat(f.CountryCode,f.ProvinceCode,f.DistrictCode)=b.HealthcareAreaCode

where 

LIMSPanelCode='HIVVL'
and LIMSObservationCode in ('HIVVL','HIVVC')
and HL7ResultStatusCode='F'
and CASE WHEN (LimsRptResult IN 
				('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')) OR (isnumeric(LimsRptResult)=1) 
					THEN 1
			 WHEN LimsRptResult in ('INVAL','Please repeat','Insufficient serum received','Insufficient for further tests','Indeterminate','Haemolysed','FAIL','Absent','Haemolysed ++','Icteric ++++','INV','This result has been checked','to confirm patient identity.','Positive','Negative','No') then 0
	END=1
	)

Select  Province,count(LabID) Tests
,sum(Suppressed) Suppressed
,count(LabID)-sum(suppressed) Unsuppressed
,cast(sum(suppressed) as float)/count(LabID) SuppressionRate
,AVG(TAT) AverageTAT
from HIVVL
where cast(TestedDate as date) between @StDate and @EDate
and Province=@Province
group by Province

else if @Province is not null and @District is not null and @Facility is null

With HIVVL as (
Select a.HealthCareAreaDesc Province, b.HealthCareAreaDesc District, f.Description Facility
,r.requestid LabID
,case r.HL7SexCode
when 'F' then 'Female'
when 'M' then 'Male'
when 'I' then 'Indeterminate'
when 'U' then 'Unknown'
else NULL
end Gender
,case 
	when r.AgeInYears=0 then '<01'
	when r.AgeInYears between 1 and 4 then '01-04'
	when r.AgeInYears between 5 and 9 then '05-09'
	when r.AgeInYears between 10 and 14 then '10-14'
	when r.AgeInYears between 15 and 19 then '15-19'
	when r.AgeInYears between 20 and 24 then '20-24'
	when r.AgeInYears between 25 and 49 then '25-49'
	when r.AgeInYears >=50 then '50+'
	else NULL
end AgeGroup
,r.AuthorisedDateTime TestedDate
,CASE WHEN (
				(
					(LimsRptResult in 
						('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')
					) OR 
					(isnumeric(LimsRptResult)=1 and cast(LimsRptResult as float)<1000)
				)) 
					THEN 1
			 else 0
	end
Suppressed,
datediff(dd,r.SpecimenDateTime,r.AuthorisedDateTime) TAT
 from

openldrdata.dbo.Requests r
inner join openldrdata.dbo.LabResults l
on r.RequestID=l.RequestID and r.OBRSetID=l.OBRSetID
left join openldrdict.dbo.Facilities f
on r.RequestingFacilityCode=f.FacilityCode
left join openldrdict.dbo.HealthcareAreas a
on concat(f.CountryCode,f.ProvinceCode)=a.HealthcareAreaCode
left join openldrdict.dbo.HealthcareAreas b
on concat(f.CountryCode,f.ProvinceCode,f.DistrictCode)=b.HealthcareAreaCode

where 

LIMSPanelCode='HIVVL'
and LIMSObservationCode in ('HIVVL','HIVVC')
and HL7ResultStatusCode='F'
and CASE WHEN (LimsRptResult IN 
				('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')) OR (isnumeric(LimsRptResult)=1) 
					THEN 1
			 WHEN LimsRptResult in ('INVAL','Please repeat','Insufficient serum received','Insufficient for further tests','Indeterminate','Haemolysed','FAIL','Absent','Haemolysed ++','Icteric ++++','INV','This result has been checked','to confirm patient identity.','Positive','Negative','No') then 0
	END=1
	)

Select  District, count(LabID) Tests
,sum(Suppressed) Suppressed
,count(LabID)-sum(suppressed) Unsuppressed
,cast(sum(suppressed) as float)/count(LabID) SuppressionRate
,AVG(TAT) AverageTAT
from HIVVL
where cast(TestedDate as date) between @StDate and @EDate
and Province=@Province and District=@District
group by Province, District

else if @Province is not null and @District is not null and @Facility is not null

With HIVVL as (
Select a.HealthCareAreaDesc Province, b.HealthCareAreaDesc District, f.Description Facility
,r.requestid LabID
,case r.HL7SexCode
when 'F' then 'Female'
when 'M' then 'Male'
when 'I' then 'Indeterminate'
when 'U' then 'Unknown'
else NULL
end Gender
,case 
	when r.AgeInYears=0 then '<01'
	when r.AgeInYears between 1 and 4 then '01-04'
	when r.AgeInYears between 5 and 9 then '05-09'
	when r.AgeInYears between 10 and 14 then '10-14'
	when r.AgeInYears between 15 and 19 then '15-19'
	when r.AgeInYears between 20 and 24 then '20-24'
	when r.AgeInYears between 25 and 49 then '25-49'
	when r.AgeInYears >=50 then '50+'
	else NULL
end AgeGroup
,r.AuthorisedDateTime TestedDate
,CASE WHEN (
				(
					(LimsRptResult in 
						('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')
					) OR 
					(isnumeric(LimsRptResult)=1 and cast(LimsRptResult as float)<1000)
				)) 
					THEN 1
			 else 0
	end
Suppressed,
datediff(dd,r.SpecimenDateTime,r.AuthorisedDateTime) TAT
 from

openldrdata.dbo.Requests r
inner join openldrdata.dbo.LabResults l
on r.RequestID=l.RequestID and r.OBRSetID=l.OBRSetID
left join openldrdict.dbo.Facilities f
on r.RequestingFacilityCode=f.FacilityCode
left join openldrdict.dbo.HealthcareAreas a
on concat(f.CountryCode,f.ProvinceCode)=a.HealthcareAreaCode
left join openldrdict.dbo.HealthcareAreas b
on concat(f.CountryCode,f.ProvinceCode,f.DistrictCode)=b.HealthcareAreaCode

where 

LIMSPanelCode='HIVVL'
and LIMSObservationCode in ('HIVVL','HIVVC')
and HL7ResultStatusCode='F'
and CASE WHEN (LimsRptResult IN 
				('<20 copies/mL','TAR','Target Not Detected','TARG','< 20','RNA not detected','<30 copies/ml','<30 copies/mL','NDET')) OR (isnumeric(LimsRptResult)=1) 
					THEN 1
			 WHEN LimsRptResult in ('INVAL','Please repeat','Insufficient serum received','Insufficient for further tests','Indeterminate','Haemolysed','FAIL','Absent','Haemolysed ++','Icteric ++++','INV','This result has been checked','to confirm patient identity.','Positive','Negative','No') then 0
	END=1
	)

Select  Facility,count(LabID) Tests
,sum(Suppressed) Suppressed
,count(LabID)-sum(suppressed) Unsuppressed
,cast(sum(suppressed) as float)/count(LabID) SuppressionRate
,AVG(TAT) AverageTAT
from HIVVL
where cast(TestedDate as date)  between @StDate and @EDate
and Province=@Province and District=@District and Facility= @Facility
group by Province, District, Facility

END
```