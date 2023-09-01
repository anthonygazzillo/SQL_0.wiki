SELECT SCD.[SystemClientID], SCD.[FileLoadID], SCD.[ProgramClientID], SCD.[LastName], SCD.[DOB], SCD.[SSN],
    SCD.[MemberID], SCD.[RowMatchID], SCD.[FirstName], TT.Rating
FROM SystemClientData SCD
LEFT JOIN #TempTable TT ON (SCD.SystemClientID = TT.SystemClientID)
LEFT JOIN FileClientData FCD ON (TT.FileClientDataID = FCD.FileClientDataID)
WHERE SCD.RowMatchID IS NULL 
    AND FCD.RowMatchID IS NULL
    AND SCD.FileLoadID = @FileLoadID
    AND EXISTS
        (
          SELECT *
          FROM SystemPlanData 
          WHERE SystemClientID = SCD.SystemClientID
          AND (ISNULL(CurrentPlanVendorID,-1) IN 
              (
                SELECT VendorID FROM ProviderVendors 
		WHERE HealthcareProviderID = 
                    (
                     SELECT HealthcareProviderID 
                     FROM FileLoad 
                     WHERE FileLoadID = @FileLoadID)
                    )
		OR 
                ISNULL(FuturePlanVendorID,-1) IN 
                    (
                     SELECT VendorID 
                     FROM ProviderVendors 
                     WHERE HealthcareProviderID = 
                         (
                          SELECT HealthcareProviderID 
                          FROM FileLoad WHERE FileLoadID = @FileLoadID
                         )
                     )
                 )
            )
	