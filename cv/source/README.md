# CV source

`cv-fr.html` and `cv-en.html` (with `cv.css`) are the source of the two PDFs in `cv/`.
Edit the HTML, then print each page to PDF with Edge (Windows, Segoe UI font):

```powershell
$edge = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
$src  = (Resolve-Path cv\source).Path
& $edge --headless --no-pdf-header-footer --print-to-pdf="$PWD\cv\CV_Faycal_Gheroufella_FR.pdf" "file:///$src\cv-fr.html"
& $edge --headless --no-pdf-header-footer --print-to-pdf="$PWD\cv\CV_Faycal_Gheroufella_EN.pdf" "file:///$src\cv-en.html"
```

Run it from the repository root. Each CV should stay on two A4 pages.
