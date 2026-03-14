curl -X POST "https://your-api-url/ERP/AuditAccounts/Analytics/Analyze" \
  -F "AnalysisType=Projections" \
  -F "File=@/path/to/your/file.pdf" \
  -F 'ProjectionParams={"ProjectionYears":3,"LoanAmount":100000,"RepaymentPeriod":5,"InterestRate":5.5}'
