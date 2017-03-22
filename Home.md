Refer to http://sqlblog.com/blogs/allen_white/archive/2009/08/14/a-couple-of-invoke-sqlcmd-issues.aspx for calling this from PowerShell


    function Generate-MergeScript([string]$tableName) {

        # see https://github.com/readyroll/generate-sql-merge/blob/master/master.dbo.sp_generate_merge.sql
        $query = "declare @mergeScript nvarchar(max); EXECute sp_generate_merge 'RefCommon', @schema = 'dbo', @include_use_db = 0, @results_to_text = 1, @mergeStatementOutput = @mergeScript output; select @mergeScript as mergeScript"
        $results = Invoke-Sqlcmd -Query $query -ServerInstance $DbServer -Database $DbName
        return $results.mergeStatementOutput
    }

    Generate-MergeScript("RefAlertType") | Out-File C:\tmp\outfile.txt