# HEILOS QR Studio

**Excel to QR Code Generator and Printable Inventory Labels**

HEILOS QR Studio is a browser-based application that converts Excel spreadsheet records into QR codes and printable inventory labels. It is designed to simplify inventory identification, stock tracking, and record labelling.

## Features

- Upload Excel workbooks (`.xlsx` and `.xls`).
- Read records from the first worksheet.
- Automatically generate QR codes for spreadsheet records.
- Preview imported spreadsheet data.
- Generate printable inventory labels.
- Display part numbers, card numbers, quantities, manufacturer details, and service information.
- Responsive interface for desktop and mobile screens.
- Process spreadsheet data directly in the browser without uploading the workbook to an application backend.

## Technologies

- HTML5
- CSS3
- JavaScript
- SheetJS (XLSX)
- QRious

## Getting Started

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Select an Excel workbook.
5. Click **Process Excel File**.
6. Review the imported records.
7. Click **Print QR Labels**.

An internet connection is required to load the external JavaScript libraries from their CDNs.

## Excel Column Format

The first worksheet should contain a header row followed by data in this order:

| Position | Field |
|---|---|
| 1 | Project |
| 2 | Stock |
| 3 | Card Type |
| 4 | MDB Part No |
| 5 | Card No |
| 6 | Date Code |
| 7 | Expiry Date |
| 8 | Quantity |
| 9 | Manufacturer |
| 10 | Service No |
| 11 | Service Date |

The application uses the first row as the header and processes the remaining non-empty records. The current QR payload retains the original comma-separated field format.

## Printing

The application prepares one printable label per non-empty spreadsheet record. Check the paper size, margins, scaling, and printer settings in your browser's print dialog before printing.

## Project Team

- **B. Mokshith Manikanta** — [@manikanta-67](https://github.com/manikanta-67)
- **K. Anirudh** — [@andykthebest-cmyk](https://github.com/andykthebest-cmyk)
- **S. Hitesh Jain** — [@hiteshjain-67](https://github.com/hiteshjain-67)

## Project Information

**Project:** HEILOS QR Studio  
**Organization:** HEILOS.TECH  
**Suggested repository:** `heilos-qr-studio`

---

Built by the HEILOS project team.
