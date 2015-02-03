Welcome to the POIRE wiki!

Its a Microsoft Ms-office(Excel,Ms Word,PowerPoint) files handling with Java with the help of the POI classes. This API was develop on the top of the POI library. Its has so many methods for working with the Ms-office files(Excel,Ms Word,PowerPoint). These methods will work on the both the binary(.xls, .doc, .ppt) and XML(.xlsx, .docx, .pptx). with the help of the NPOIFSFileSystem & OPCPackage classes in the POI. with these classes the reading and writing into file would be faster. In this i included so many user friendly methods with the help of POI Library.

### **Usages**

    * These methods are mainly useful for the Automation testing if you want to read the data from the Excel on different sheets.
    * These methods will helpful while making any automation framework(Data driven & Hybrid) with the Test data as Excel.
    * These Methods will be helpful in development when ever it require to read/write the data from the excel.
    * This will be very helpful for selenium 2.0 (WebDriver) frameworks as a test data reading from excel.

## **Features**
    
    * Create a new XLS, XLSX excel sheet.
    * Get the data as per the excel format.If the cell having a formula it can be formated while retriving the data.
    * Get the Excel Column data as a ArrayList<String> With specified column number/column Header and its sheet number/Name.
    * Get the Excel row data as a ArrayList<String> With specified row Number/row header and its number/Name.
    * Update random data in the existing Excel row with specified columnPositions values. update data may be random string or number can be possible.
    * Update the data with specified arrayList in existing Excel row with columnPositions values.
    * Update the data with specified arrayList in existing Excel row data with columnPositions values.
    * Create/Update the data with specified arrayList based on sheet number insed in existing Excel.
    * Create/Update the row with specified arrayList based on the sheet name in existing Excel.
    * Create/Update the row from column position with specified arrayList based on the sheet name/sheet Number Index in existing Excel.
    * Create/Update the row with same data from column position with specified rowdata based on the sheet name in existing Excel.

