# 📊 RFQ Dashboard (Excel add-in)

![Excel add-in](https://img.shields.io/badge/Excel-Add--in-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Office.js](https://img.shields.io/badge/Office.js-D83B01?style=flat-square&logo=microsoftoffice&logoColor=white) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

An Excel add-in that turns an RFQ (request for quotation) tracking sheet into a live management dashboard, so the team can see the whole quotation pipeline at a glance instead of filtering the sheet by hand.

## What it shows

- **Status, priority and category** of every RFQ
- **Monthly trend** and **turnaround time**
- **Target date alerts** and **delay days**
- **Customer-wise, process-wise and country/state-wise** analysis
- **Export vs domestic**, tonnage bands and casting grades
- **Owner load** and **quotations pending**
- Customer names are merged automatically (same name with different case, spacing or "Pvt Ltd")

## How it works

1. The add-in opens as a task pane inside Excel.
2. It reads the data from the workbook with **Office.js** (`Excel.run`).
3. The parser cleans and groups the rows, and **Chart.js** draws the dashboard.
4. Change the sheet, refresh the pane, and the dashboard updates. No server, no database: the data never leaves Excel.

## Run it

- Host the files (for example with GitHub Pages) and point an Office add-in manifest at `index.html`.
- In Excel: **Insert → Add-ins → Upload My Add-in**, then pick the manifest.

---

Built by **Devendra Gangurde** · [Portfolio](https://devenzportfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/devendra-gangurde-43620a262/) · [GitHub](https://github.com/Devenzz)
