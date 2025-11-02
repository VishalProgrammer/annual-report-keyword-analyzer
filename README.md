Annual Report Keyword & Context Analyzer (Python)

This Python tool helps analyze how companies’ focus areas evolve over time by scanning annual reports (PDFs) and counting how often specific keywords appear.  

It also extracts a few sentences around each keyword hit to enable contextual analysis — helping you see how these terms are used (e.g., sustainability, innovation, cost efficiency, etc.)

Note that the program extracts the year of report from the pdf file names. So ensure that the file names in your pdf contain the year of report (for e.g. Annual Report 2022/ Annual_22/ FY22)

---

 Key Features

Automated Keyword Counting
Scans all PDFs in a specified folder and counts keyword occurrences across all documents.

Context Extraction  
Generates a *Context* tab in Excel showing a few sentences around each keyword match.

Keyword Variations  
Recognizes explicit variations — for example:  
`"new product"` → also counts `"product launch"`, `"new offering"`, etc.

Excel Output  
Creates a clean Excel file with:
- Counts Tab: keyword frequency by file  
- Context Tab: keyword usage snippets  

Plug-and-Play
Just update one variable (`folder_path`) to point to your PDF folder — no manual labeling or annotation required.

---

Example Output

| Keyword | 2010 | 2015 | 2020 | 2023 |
|----------|------|------|------|------|
| new product | 18 | 25 | 32 | 30 |
| innovation | 22 | 27 | 45 | 40 |
| efficiency | 12 | 18 | 33 | 38 |
| productivity | 6 | 8 | 12 | 28 |

