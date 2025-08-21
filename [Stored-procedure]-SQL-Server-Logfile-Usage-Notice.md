在 Agent 建立 logfile_monitor_alert 作業，內容:

exec [dbo].[sp_logfile_monitor]
@operatorname = 'DBA',
@profile_name='tpeeapdb02_sql',
@apname='MIM FDCDB[FAB AB]',
@threshold=70,
@threshold_s=30480,
@mailtrigger=0
---------------------------------------------------------

資料庫新增預存程序:
USE [DBA]
GO

/****** Object:  StoredProcedure [dbo].[sp_logfile_monitor]    Script Date: 2025/8/21 下午 01:40:02 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE　PROCEDURE [dbo].[sp_logfile_monitor] 
(
@operatorname nvarchar(max),
@profile_name nvarchar(max),
@apname nvarchar(24),
@threshold int = 80,
@threshold_s int = 10240,
@mailtrigger int = 0,
@smstrigger int = 0
)
AS

DECLARE @body nvarchar(max)
DECLARE @xml nvarchar(max)
DECLARE @subject nvarchar(max)
DECLARE @OperatorEmailAddress nvarchar(100) 
DECLARE @svrname nvarchar(24)
DECLARE @subject_sms nvarchar(50)
DECLARE @body_sms nvarchar(50)
select @svrname=@@servername

BEGIN
CREATE TABLE  #lf  (  database_name sysname,[Total_Space_MB]　decimal(10,1),[Percent_Used] int) 
 EXEC  sp_msforeachdb  ' 
use ? 
insert into #lf select
db_name() database_name,
cast((total_log_size_in_bytes)*1.0/1024/1024 as decimal(10,1))
as Total_Space_MB,
cast(used_log_space_in_percent AS INT)
AS Percent_Used
from sys.dm_db_log_space_usage　(NOLOCK)
' 
SET @body ='<html><body>
<H3>SQL Server Datafile Usage Info</H3>
<H3>Host Name : '+@svrname+'</H3>
<H3>Application : '+@apname+'</H3>
<H4>Description : </H4>
<H4>The notice is used to prevent SQL Server transaction log growth abnormally </H4>
<H4>[size threshold] : '+convert(nvarchar(10),@threshold_s)+'   [usage threshold] : '+convert(nvarchar(3),@threshold)+' </H4>
<table border = 1> 
<tr>
<th> DatabaseName </th> <th> Total_Space(MB) </th><th> Percent_Used </th></tr>'


SET @xml = CAST(( SELECT database_name AS 'td','',
case when [Total_Space_MB] >= @threshold_s Then 'color:red;font-weight:bold' END [td/@style],
[Total_Space_MB]　as 'td','',
case when [Percent_Used] >= @threshold Then 'color:red;font-weight:bold' END [td/@style],
case when [Percent_Used] is NULL then 0 else [Percent_Used] end AS 'td'
FROM #lf
FOR XML PATH('tr'),TYPE   ) AS  NVARCHAR(MAX))

IF EXISTS (select 1  from #lf where  [Percent_Used] >= @threshold　or [Total_Space_MB] >= @threshold_s ) BEGIN select @mailtrigger=1,@smstrigger=1 END

SET @body = @body + @xml +'</table></body></html>'
SET @subject = '['+@svrname +']SQL Server Logfile Usage Notice'

SET @OperatorEmailAddress = (SELECT email_address 
                             FROM msdb.dbo.sysoperators
                             WHERE [name] = @operatorname)

IF @mailtrigger=1
BEGIN
exec msdb.dbo.sp_send_dbmail
@profile_name=@profile_name, 
@recipients=@OperatorEmailAddress,
@subject= @subject,
@body=@body,
@body_format=HTML 
END

SET @subject_sms = '['+@svrname +']SQL Server Logfile Usage Alert'
SET @body_sms = '[SMS_ANDYJ]Logfile HWM over threshold '+ convert(nvarchar(3),@threshold)

IF @smstrigger=1
BEGIN
exec msdb.dbo.sp_send_dbmail
@profile_name=@profile_name, 
@recipients='infra@winfoundry.com',
@subject= @subject_sms,
@body=@body_sms,
@body_format=TEXT 
END

DROP TABLE  #lf

END
GO


