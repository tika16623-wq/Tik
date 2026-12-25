# ExcelFlow Pro: full source code

Save each block under the path in its heading, then run `npm install` and `npm run dist` on Windows.
The two icon files (build/icon.ico, build/icon.png) are binary and are only in the ZIP.

## Files

- package.json
- vite.config.mjs
- index.html
- README.md
- build/make-installer.js
- electron/lib/database.js
- electron/lib/generate.js
- electron/lib/preview.js
- electron/lib/print.js
- electron/lib/print.ps1
- electron/lib/records.js
- electron/lib/refs.js
- electron/lib/suggest.js
- electron/lib/values.js
- electron/lib/workbook.js
- electron/main.js
- electron/preload.js
- electron/workers/generate.js
- electron/workers/task.js
- src/App.jsx
- src/components/Grid.jsx
- src/main.jsx
- src/pages/mapping.jsx
- src/pages/print.jsx
- src/pages/run.jsx
- src/pages/setup.jsx
- src/styles.css
- src/ui.jsx
- test/engine.test.js
- test/make_fixtures.py
- test/print.test.js
- test/ui.js

## package.json

~~~~json
{
  "name": "excelflow-pro",
  "version": "1.0.0",
  "description": "Offline Excel template automation",
  "main": "electron/main.js",
  "scripts": {
    "build": "vite build",
    "start": "vite build && electron .",
    "test": "node --test test/engine.test.js test/print.test.js",
    "dist": "vite build && electron-builder --win nsis --x64",
    "dist:linux": "vite build && electron-builder --win dir --x64 && node build/make-installer.js"
  },
  "author": "ExcelFlow Pro",
  "license": "UNLICENSED",
  "dependencies": {
    "exceljs": "^4.4.0",
    "jszip": "^3.10.2",
    "xlsx": "^0.18.5"
  },
  "devDependencies": {
    "@tailwindcss/vite": "^4.3.5",
    "@vitejs/plugin-react": "^6.4.0",
    "electron": "^45.8.2",
    "electron-builder": "^26.18.0",
    "lucide-react": "^1.96.0",
    "playwright-core": "^1.66.1",
    "react": "^19.3.1",
    "react-dom": "^19.3.1",
    "tailwindcss": "^4.3.5",
    "vite": "^8.4.6"
  },
  "productName": "ExcelFlow Pro",
  "private": true,
  "build": {
    "appId": "com.excelflow.pro",
    "productName": "ExcelFlow Pro",
    "directories": {
      "output": "release",
      "buildResources": "build"
    },
    "files": [
      "electron/**",
      "dist/**",
      "package.json"
    ],
    "win": {
      "target": [
        {
          "target": "nsis",
          "arch": [
            "x64"
          ]
        }
      ],
      "icon": "build/icon.ico"
    },
    "nsis": {
      "oneClick": false,
      "allowToChangeInstallationDirectory": true,
      "createDesktopShortcut": true,
      "artifactName": "ExcelFlow-Pro-Setup-${version}.${ext}"
    },
    "asarUnpack": [
      "electron/lib/print.ps1"
    ]
  }
}
~~~~

## vite.config.mjs

~~~~js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwind from '@tailwindcss/vite';
export default defineConfig({ base: './', plugins: [react(), tailwind()] });
~~~~

## index.html

~~~~html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'" />
  <title>ExcelFlow Pro</title>
</head>
<body><div id="root"></div><script type="module" src="/src/main.jsx"></script></body>
</html>
~~~~

## README.md

~~~~markdown
# ExcelFlow Pro

Offline Windows application that fills one Excel template for every person in a database.

## Build (Node 22+)
    npm ci
    npm test            # engine tests (needs Python with openpyxl and Pillow; set PYTHON if needed)
    npm start           # run in development
    npm run dist        # on Windows: installer in release/
    npm run dist:linux  # on Linux: installer built with makensis

## Layout
- electron/lib/workbook.js: template preservation engine (edits only mapped cells inside the .xlsx package)
- electron/lib/print.ps1: printing through the installed Microsoft Excel
- electron/main.js, preload.js, workers/: secure bridge and background processing
- src/: React interface

## Limits
- The installer is not code-signed, so Windows SmartScreen shows a warning.
- .xls templates lose their formatting when converted. Save them as .xlsx in Excel first.
- Output is .xlsx. All sheets of the template are kept.
- Printing requires Microsoft Excel.
- The template preview is an approximation (images and charts are not drawn).
- The xlsx (SheetJS) package from npm is 0.18.5, which has known advisories for malicious input files.
  Only import databases you trust, or upgrade to the release from https://cdn.sheetjs.com.
~~~~

## build/make-installer.js

~~~~js
// Builds the Windows installer with native makensis (no Wine needed): node build/make-installer.js
const fs = require('fs'), path = require('path');
const { execFileSync } = require('child_process');
const root = path.join(__dirname, '..'), app = path.join(root, 'release', 'win-unpacked');
const { version } = require('../package.json');
const files = [], dirs = [];
(function walk(dir, rel) {
  for (const e of fs.readdirSync(dir, { withFileTypes: true })) {
    const r = rel ? `${rel}\\${e.name}` : e.name;
    if (e.isDirectory()) { walk(path.join(dir, e.name), r); dirs.push(r); } else files.push(r);
  }
})(app, '');
const key = 'Software\\Microsoft\\Windows\\CurrentVersion\\Uninstall\\ExcelFlowPro';
const script = `Unicode true
!include "MUI2.nsh"
!include "x64.nsh"
Name "ExcelFlow Pro"
OutFile "${root}/release/ExcelFlow-Pro-Setup-${version}.exe"
RequestExecutionLevel user
InstallDir "$LOCALAPPDATA\\Programs\\ExcelFlow Pro"
SetCompressor /SOLID lzma
!define MUI_ICON "${root}/build/icon.ico"
!define MUI_UNICON "${root}/build/icon.ico"
!define MUI_FINISHPAGE_RUN "$INSTDIR\\ExcelFlow Pro.exe"
!insertmacro MUI_PAGE_WELCOME
!define MUI_PAGE_CUSTOMFUNCTION_LEAVE OwnFolder
!insertmacro MUI_PAGE_DIRECTORY
!insertmacro MUI_PAGE_INSTFILES
!insertmacro MUI_PAGE_FINISH
!insertmacro MUI_UNPAGE_CONFIRM
!insertmacro MUI_UNPAGE_INSTFILES
!insertmacro MUI_LANGUAGE "English"
Function .onInit
  \${IfNot} \${RunningX64}
    MessageBox MB_ICONSTOP "ExcelFlow Pro requires 64-bit Windows 10 or 11."
    Abort
  \${EndIf}
FunctionEnd
; Always install into a folder of our own.
Function OwnFolder
  StrCpy $0 $INSTDIR "" -13
  StrCmp $0 "ExcelFlow Pro" +2
  StrCpy $INSTDIR "$INSTDIR\\ExcelFlow Pro"
FunctionEnd
Section
  SetOutPath "$INSTDIR"
  File /r "${app}/*.*"
  WriteUninstaller "$INSTDIR\\Uninstall.exe"
  CreateShortcut "$SMPROGRAMS\\ExcelFlow Pro.lnk" "$INSTDIR\\ExcelFlow Pro.exe"
  CreateShortcut "$DESKTOP\\ExcelFlow Pro.lnk" "$INSTDIR\\ExcelFlow Pro.exe"
  WriteRegStr HKCU "${key}" "DisplayName" "ExcelFlow Pro"
  WriteRegStr HKCU "${key}" "DisplayVersion" "${version}"
  WriteRegStr HKCU "${key}" "DisplayIcon" "$INSTDIR\\ExcelFlow Pro.exe"
  WriteRegStr HKCU "${key}" "UninstallString" '"$INSTDIR\\Uninstall.exe"'
SectionEnd
; Removes only installed files. User templates, projects and generated documents are kept.
Section "Uninstall"
${files.map((f) => `  Delete "$INSTDIR\\${f}"`).join('\n')}
${dirs.map((d) => `  RMDir "$INSTDIR\\${d}"`).join('\n')}
  Delete "$INSTDIR\\Uninstall.exe"
  RMDir "$INSTDIR"
  Delete "$SMPROGRAMS\\ExcelFlow Pro.lnk"
  Delete "$DESKTOP\\ExcelFlow Pro.lnk"
  DeleteRegKey HKCU "${key}"
SectionEnd
`;
const nsi = path.join(root, 'release', 'installer.nsi');
fs.writeFileSync(nsi, script);
execFileSync('makensis', ['-V2', nsi], { stdio: 'inherit' });
~~~~

## electron/lib/database.js

~~~~js
'use strict';
const XLSX = require('xlsx');
const fs = require('fs');
const { isEmpty } = require('./values');

function readWorkbook(file) {
  const buf = fs.readFileSync(file);
  if (/\.csv$/i.test(file)) {
    let text;
    if (buf[0] === 0xff && buf[1] === 0xfe) text = new TextDecoder('utf-16le').decode(buf);
    else try { text = new TextDecoder('utf-8', { fatal: true }).decode(buf); } catch { text = new TextDecoder('windows-1252').decode(buf); }
    return XLSX.read(text.replace(/^\uFEFF/, ''), { type: 'string', raw: true }); // raw keeps leading zeros
  }
  return XLSX.read(buf, { type: 'buffer', cellNF: true, cellText: true });
}

function convertCell(c, date1904) {
  if (!c || c.v === undefined || c.t === 'e' || c.t === 'z') return '';
  if (c.t === 'b') return ['b', c.v, c.v ? 'TRUE' : 'FALSE'];
  if (c.t === 'n') {
    if (c.z && XLSX.SSF.is_date(c.z)) return ['d', date1904 ? c.v + 1462 : c.v, c.w || ''];
    const w = c.w && /^-?\d+(\.\d+)?$/.test(c.w) && /^0\d/.test(c.w) ? c.w : String(c.v);
    return ['n', c.v, w];
  }
  return String(c.v);
}

function loadDatabase(file, sheetName) {
  const wb = readWorkbook(file);
  const sheet = wb.SheetNames.includes(sheetName) ? sheetName : wb.SheetNames[0];
  const ws = wb.Sheets[sheet];
  if (!ws?.['!ref']) throw new Error('The selected sheet is empty.');
  const range = XLSX.utils.decode_range(ws['!ref']);
  if (range.e.c - range.s.c > 500) range.e.c = range.s.c + 500;
  const date1904 = !!wb.Workbook?.WBProps?.date1904;
  const grid = [];
  for (let r = range.s.r; r <= range.e.r; r++) {
    const row = [];
    for (let c = range.s.c; c <= range.e.c; c++) row.push(convertCell(ws[XLSX.utils.encode_cell({ r, c })], date1904));
    if (row.some((v) => !isEmpty(v))) grid.push(row);
  }
  if (!grid.length) throw new Error('No data found.');
  // Header row: the row among the first 10 with the most distinct text cells (earliest wins).
  let headerAt = 0, best = -1;
  grid.slice(0, 10).forEach((row, i) => {
    const score = new Set(row.filter((v) => typeof v === 'string' && v.trim())).size;
    if (score > best) { best = score; headerAt = i; }
  });
  const used = new Map();
  const keep = grid[0].map((_, c) => c).filter((c) => grid.slice(headerAt).some((row) => !isEmpty(row[c])));
  const headers = keep.map((c) => {
    const base = String(Array.isArray(grid[headerAt][c]) ? grid[headerAt][c][2] : grid[headerAt][c]).trim() || `Column ${XLSX.utils.encode_col(c + range.s.c)}`;
    const n = (used.get(base.toLowerCase()) || 0) + 1; used.set(base.toLowerCase(), n);
    return n > 1 ? `${base} (${n})` : base;
  });
  const rows = grid.slice(headerAt + 1).map((row) => keep.map((c) => row[c]));
  return { sheets: wb.SheetNames, sheet, headers, rows };
}
module.exports = { loadDatabase, readWorkbook };
~~~~

## electron/lib/generate.js

~~~~js
'use strict';
const fs = require('fs');
const path = require('path');
const { fillTemplate, verifyOutput, openPackage, sheetFacts, cellProblem } = require('./workbook');
const records = require('./records');

async function validateMappings(master, mappings) {
  const errors = [];
  if (!mappings.length) return ['Map at least one database column to a cell.'];
  const pkg = await openPackage(master);
  const seen = new Set(), facts = {};
  for (const m of mappings) {
    const where = `${m.sheet}!${m.cell}`;
    if (seen.has(where)) errors.push(`${where} is assigned more than once.`);
    seen.add(where);
    const sheet = pkg.sheets.find((s) => s.name === m.sheet);
    if (!sheet) { errors.push(`Worksheet "${m.sheet}" is not in the template.`); continue; }
    facts[m.sheet] ||= await sheetFacts(pkg, sheet);
    const problem = cellProblem(facts[m.sheet], m.cell);
    if (problem) errors.push(`${m.sheet}: ${problem}.`);
  }
  return errors;
}

// control: { cancelled, wait(): Promise }. onResult is called once per selected record.
async function generateBatch(job, control, onResult) {
  const { templatePath, outputDir, headers, rows, indices, mappings, pattern, skipInvalid, requiredColumns, dateOrder } = job;
  const master = fs.readFileSync(templatePath); // read once, never written
  const errors = await validateMappings(master, mappings);
  for (const m of mappings) if (!headers.includes(m.column)) errors.push(`Column "${m.column}" is not in the database.`);
  if (errors.length) throw new Error(errors.join(' '));
  const { date1904 } = await openPackage(master);
  fs.mkdirSync(outputDir, { recursive: true });
  const used = new Set();
  for (const index of indices) {
    await control.wait();
    if (control.cancelled) return 'cancelled';
    const row = rows[index];
    const result = { record: index + 1, name: records.personName(headers, row), status: 'success', file: '', error: '' };
    try {
      const problems = records.recordProblems(headers, row, mappings, requiredColumns, dateOrder);
      if (problems.length && skipInvalid) { result.status = 'skipped'; result.error = problems.join('; '); }
      else {
        const plan = records.buildPlan(headers, row, mappings, { dateOrder, date1904 });
        const buffer = await fillTemplate(master, plan);
        await verifyOutput(buffer, plan);
        const base = records.fileBase(pattern, headers, row, index + 1, dateOrder);
        result.file = records.uniqueName(base, used, (n) => fs.existsSync(path.join(outputDir, n)));
        fs.writeFileSync(path.join(outputDir, result.file), buffer, { flag: 'wx' }); // never overwrites
        if (problems.length) result.error = `Generated with warnings: ${problems.join('; ')}`;
      }
    } catch (e) {
      result.status = 'failed'; result.file = ''; result.error = e.message;
      if (['ENOSPC', 'EACCES', 'EPERM', 'EROFS'].includes(e.code)) { onResult(result); throw new Error(`Cannot write to the output folder (${e.code}).`); }
    }
    onResult(result);
  }
  return 'completed';
}
module.exports = { generateBatch, validateMappings };
~~~~

## electron/lib/preview.js

~~~~js
'use strict';
// Read-only rendering model of a template (ExcelJS). Never used to write output files.
const ExcelJS = require('exceljs');
const { numToCol, parseRange } = require('./refs');
const { openPackage } = require('./workbook');
const JSZip = require('jszip');

// ExcelJS cannot parse some drawings (charts, shapes). Load a throw-away copy without them.
async function loadForReading(buffer) {
  const zip = await JSZip.loadAsync(buffer);
  for (const name of Object.keys(zip.files)) {
    if (/^xl\/(drawings|charts|chartsheets)\//.test(name)) { zip.remove(name); continue; }
    if (/^xl\/worksheets\/[^/]+\.xml$/.test(name)) zip.file(name, (await zip.file(name).async('string')).replace(/<(\w+:)?(drawing|legacyDrawing|legacyDrawingHF|picture)\s[^>]*\/>/g, ''));
    else if (/^xl\/worksheets\/_rels\//.test(name)) zip.file(name, (await zip.file(name).async('string')).replace(/<Relationship\s[^>]*(drawing|image)[^>]*\/>/gi, ''));
  }
  const wb = new ExcelJS.Workbook();
  await wb.xlsx.load(await zip.generateAsync({ type: 'nodebuffer' }));
  return wb;
}

const INDEXED = ['000000', 'FFFFFF', 'FF0000', '00FF00', '0000FF', 'FFFF00', 'FF00FF', '00FFFF', '000000', 'FFFFFF', 'FF0000', '00FF00', '0000FF', 'FFFF00', 'FF00FF', '00FFFF', '800000', '008000', '000080', '808000', '800080', '008080', 'C0C0C0', '808080'];
function colorFn(themeXml) {
  const scheme = /<a:clrScheme[\s\S]*?<\/a:clrScheme>/.exec(themeXml)?.[0] || '';
  const list = [...scheme.matchAll(/(?:srgbClr val|lastClr)="([0-9A-Fa-f]{6})"/g)].map((m) => m[1]);
  const theme = list.length >= 10 ? [list[1], list[0], list[3], list[2], ...list.slice(4)] : ['FFFFFF', '000000', 'E7E6E6', '44546A', '4472C4', 'ED7D31', 'A5A5A5', 'FFC000', '5B9BD5', '70AD47'];
  return (c) => {
    if (!c) return undefined;
    if (c.argb) return `#${c.argb.slice(-6)}`;
    let hex = c.theme !== undefined ? theme[c.theme] : INDEXED[c.indexed];
    if (!hex) return undefined;
    const t = c.tint || 0;
    return '#' + [0, 2, 4].map((i) => { const v = parseInt(hex.slice(i, i + 2), 16); return Math.round(t < 0 ? v * (1 + t) : v + (255 - v) * t).toString(16).padStart(2, '0'); }).join('');
  };
}
function display(value, numFmt) {
  if (value === null || value === undefined) return '';
  if (value instanceof Date) return value.toISOString().slice(0, 10).split('-').reverse().join('/');
  if (typeof value === 'object') {
    if (value.richText) return value.richText.map((r) => r.text).join('');
    if (value.text !== undefined) return display(value.text);
    if (value.formula || value.sharedFormula) return value.result === undefined ? '=' + (value.formula || value.sharedFormula) : display(value.result, numFmt);
    return value.error || '';
  }
  if (typeof value === 'number' && numFmt) {
    if (numFmt.includes('%')) return `${(value * 100).toFixed((/\.(0+)%/.exec(numFmt)?.[1] || '').length)}%`;
    const d = /\.(0+)/.exec(numFmt);
    if (/#,##0|0\.0/.test(numFmt)) return value.toLocaleString('en-US', { minimumFractionDigits: d?.[1].length || 0, maximumFractionDigits: d?.[1].length || 0 });
  }
  return String(value);
}
async function previewTemplate(buffer, maxRows = 200, maxCols = 52) {
  const pkg = await openPackage(buffer);
  const color = colorFn(await pkg.text('xl/theme/theme1.xml'));
  let wb;
  try { wb = await loadForReading(buffer); } catch (e) { throw new Error(`This workbook cannot be previewed: ${e.message}`); }
  return wb.worksheets.map((ws) => {
    const merges = (ws.model.merges || []).map(parseRange).filter(Boolean);
    const lastRow = Math.max(ws.rowCount, ...merges.map((m) => m.r2), 20) + 5;
    const lastCol = Math.max(ws.columnCount, ...merges.map((m) => m.c2), 8) + 2;
    const rows = Math.min(lastRow, maxRows), cols = Math.min(lastCol, maxCols);
    const widths = [], heights = [], hiddenCols = [], hiddenRows = [], cells = {};
    for (let c = 1; c <= cols; c++) { const col = ws.getColumn(c); widths.push(Math.round((col.width || 9) * 7 + 5)); if (col.hidden) hiddenCols.push(c); }
    for (let r = 1; r <= rows; r++) {
      const row = ws.findRow(r);
      heights.push(Math.round((row?.height || 15) * 1.333)); if (row?.hidden) hiddenRows.push(r);
      row?.eachCell({ includeEmpty: true }, (cell, c) => {
        if (c > cols || (cell.isMerged && cell.master.address !== cell.address)) return;
        const st = cell.style || {}, f = st.font || {}, a = st.alignment || {}, b = st.border || {};
        const style = {};
        if (f.name) style.fontFamily = `"${f.name}", Calibri, sans-serif`;
        if (f.size) style.fontSize = `${f.size * 1.2}px`;
        if (f.bold) style.fontWeight = 700;
        if (f.italic) style.fontStyle = 'italic';
        if (f.underline) style.textDecoration = 'underline';
        if (color(f.color)) style.color = color(f.color);
        if (st.fill?.type === 'pattern' && st.fill.pattern === 'solid') style.background = color(st.fill.fgColor);
        if (a.horizontal) style.textAlign = a.horizontal === 'centerContinuous' ? 'center' : a.horizontal;
        style.verticalAlign = a.vertical === 'top' ? 'top' : a.vertical === 'middle' ? 'middle' : 'bottom';
        if (a.wrapText) style.whiteSpace = 'pre-wrap';
        for (const side of ['top', 'right', 'bottom', 'left']) if (b[side]?.style)
          style[`border${side[0].toUpperCase()}${side.slice(1)}`] = `${/thick/.test(b[side].style) ? 3 : /medium|double/.test(b[side].style) ? 2 : 1}px ${b[side].style === 'double' ? 'double' : /dash|dot/.test(b[side].style) ? 'dashed' : 'solid'} ${color(b[side].color) || '#000'}`;
        cells[cell.address] = { t: display(cell.value, cell.numFmt), f: cell.formula || undefined, nf: cell.numFmt || undefined, style, font: f.name ? `${f.name} ${f.size || ''}` : undefined };
      });
    }
    return { name: ws.name, state: ws.state, rows, cols, truncated: lastRow - 5 > maxRows || lastCol - 2 > maxCols, widths, heights, hiddenCols, hiddenRows, cells,
      merges: merges.map((m) => ({ ...m, ref: `${numToCol(m.c1)}${m.r1}:${numToCol(m.c2)}${m.r2}` })) };
  });
}
module.exports = { previewTemplate, loadForReading };
~~~~

## electron/lib/print.js

~~~~js
'use strict';
const fs = require('fs');
const os = require('os');
const path = require('path');
const { spawn } = require('child_process');

// powershell.exe cannot read inside app.asar; the script is unpacked at build time.
const SCRIPT = path.join(__dirname, 'print.ps1').replace('app.asar' + path.sep, 'app.asar.unpacked' + path.sep);
const powershell = () => path.join(process.env.SystemRoot || 'C:\\Windows', 'System32', 'WindowsPowerShell', 'v1.0', 'powershell.exe');

function startPrint({ files, printer, copies, sheet }, onEvent, { command = powershell(), prefix = ['-NoProfile', '-NonInteractive', '-ExecutionPolicy', 'Bypass', '-File', SCRIPT] } = {}) {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'excelflow-print-'));
  const jobFile = path.join(dir, 'job.json'), cancelFile = path.join(dir, 'cancel');
  fs.writeFileSync(jobFile, JSON.stringify({ files, printer, copies, sheet, cancelFile }));
  const child = spawn(command, [...prefix, '-JobFile', jobFile], { windowsHide: true });
  let buffer = '', errorText = '', ended = false;
  const end = (error) => {
    if (ended) return;
    ended = true;
    fs.rmSync(dir, { recursive: true, force: true });
    onEvent({ type: 'end', error });
  };
  let fatal = '';
  child.stdout.setEncoding('utf8');
  child.stdout.on('data', (chunk) => {
    const lines = (buffer + chunk).split(/\r?\n/);
    buffer = lines.pop();
    for (const line of lines) {
      const [kind, index, message = ''] = line.split('|');
      if (kind === 'OK' || kind === 'ERR') onEvent({ type: 'file', index: Number(index), ok: kind === 'OK', message });
      if (kind === 'FATAL') fatal = message;
      if (kind === 'CANCELLED') onEvent({ type: 'cancelled' });
    }
  });
  child.stderr.on('data', (d) => { errorText = (errorText + d).slice(-500); });
  child.on('error', () => end('Printing is only available on Windows with Microsoft Excel installed.'));
  child.on('close', (code) => end(fatal || (code ? errorText.trim() || 'Printing failed.' : '')));
  return { cancel: () => { if (!ended) fs.writeFileSync(cancelFile, ''); } };
}
module.exports = { startPrint };
~~~~

## electron/lib/print.ps1

~~~~powershell
# Prints workbooks with the locally installed Microsoft Excel.
# The job is read from a JSON file, so file names are never part of the command line.
param([Parameter(Mandatory = $true)][string]$JobFile)
$ErrorActionPreference = 'Stop'
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$job = Get-Content -LiteralPath $JobFile -Raw -Encoding UTF8 | ConvertFrom-Json

function Send($kind, $index, $message) { [Console]::Out.WriteLine("$kind|$index|$(("$message") -replace '[\r\n|]+', ' ')") }

$excel = $null; $network = $null; $previous = $null
try {
    if ($job.printer) {
        # Excel uses the Windows default printer at start-up; switch it and restore it afterwards.
        $previous = (Get-CimInstance Win32_Printer -Filter 'Default=True').Name
        $network = New-Object -ComObject WScript.Network
        $network.SetDefaultPrinter($job.printer)
    }
    try { $excel = New-Object -ComObject Excel.Application }
    catch { Send 'FATAL' 0 'Microsoft Excel is required for printing and was not found on this computer.'; exit 2 }
    $excel.Visible = $false
    $excel.DisplayAlerts = $false
    $excel.AutomationSecurity = 3   # macros disabled
    $i = 0
    foreach ($file in $job.files) {
        if (Test-Path -LiteralPath $job.cancelFile) { Send 'CANCELLED' $i ''; break }
        $book = $null
        try {
            $book = $excel.Workbooks.Open($file, 0, $true)   # no link update, read-only
            $target = $book
            if ($job.sheet) { $target = $book.Worksheets.Item([string]$job.sheet) }
            $missing = [Type]::Missing
            $target.PrintOut($missing, $missing, [int]$job.copies) | Out-Null
            Send 'OK' $i ''
        }
        catch { Send 'ERR' $i $_.Exception.Message }
        finally { if ($book) { $book.Close($false); [void][Runtime.InteropServices.Marshal]::ReleaseComObject($book) } }
        $i++
    }
}
catch { Send 'FATAL' 0 $_.Exception.Message; exit 1 }
finally {
    if ($excel) { $excel.Quit(); [void][Runtime.InteropServices.Marshal]::ReleaseComObject($excel) }
    if ($network -and $previous) { $network.SetDefaultPrinter($previous) }
}
~~~~

## electron/lib/records.js

~~~~js
'use strict';
const { isEmpty, asText, typeProblem, toCellValue } = require('./values');
const norm = (s) => String(s).normalize('NFD').replace(/[\u0300-\u036f]/g, '').toLowerCase().replace(/[^\p{L}\p{N}]+/gu, ' ').trim();
const tokenOf = (header) => norm(header).replace(/ /g, '_').toUpperCase();

function nameColumn(headers) {
  const h = headers.map(norm);
  const i = h.findIndex((x) => /^(full name|name|nom complet|nom et prenom|nom prenom|employee name|student name)$/.test(x));
  return i >= 0 ? i : h.findIndex((x) => /\b(name|nom)\b/.test(x));
}
function personName(headers, row) {
  const i = nameColumn(headers);
  if (i >= 0) {
    const first = headers.map(norm).findIndex((x) => /^(first name|prenom)$/.test(x));
    return [first >= 0 && first !== i ? asText(row[first]) : '', asText(row[i])].join(' ').trim();
  }
  return asText(row.find((c) => !isEmpty(c)));
}

const RESERVED = /^(con|prn|aux|nul|com\d|lpt\d)(\..*)?$/i;
function sanitize(name) {
  let s = String(name).replace(/[<>:"/\\|?*\u0000-\u001f]/g, ' ').replace(/\s+/g, '_').replace(/_+/g, '_').replace(/^[._]+|[._ ]+$/g, '');
  s = [...s].slice(0, 120).join('');
  return !s ? '' : RESERVED.test(s) ? `_${s}` : s;
}
function fileBase(pattern, headers, row, rowNumber, dateOrder) {
  const tokens = new Map(headers.map((h, i) => [tokenOf(h), i]));
  const out = String(pattern).replace(/\{([^{}]+)\}/g, (_, t) => {
    if (t.toUpperCase() === 'ROW') return String(rowNumber);
    const i = tokens.get(tokenOf(t));
    return i === undefined ? '' : asText(row[i], dateOrder).replace(/[/.]/g, '-');
  });
  return sanitize(out) || `Record_${rowNumber}`;
}
// Case-insensitive uniqueness (Windows), against this batch and files already on disk.
function uniqueName(base, used, exists) {
  let name = `${base}.xlsx`;
  for (let n = 2; used.has(name.toLowerCase()) || exists(name); n++) name = `${base}_${n}.xlsx`;
  used.add(name.toLowerCase());
  return name;
}

function recordProblems(headers, row, mappings, requiredColumns, dateOrder) {
  const out = [];
  for (const column of requiredColumns) { const i = headers.indexOf(column); if (i >= 0 && isEmpty(row[i])) out.push(`${column} is missing`); }
  for (const m of mappings) {
    const i = headers.indexOf(m.column);
    if (i < 0) continue;
    if (m.required && isEmpty(row[i])) out.push(`${m.field || m.column} is missing`);
    const p = typeProblem(row[i], m.type, dateOrder);
    if (p) out.push(`${m.field || m.column} ${p}`);
  }
  return [...new Set(out)];
}
function analyze(headers, rows, { mappings = [], requiredColumns = [], keyColumn = '', dateOrder = 'DMY' } = {}) {
  const key = headers.indexOf(keyColumn);
  const seen = new Map(), flags = [], missingByColumn = headers.map(() => 0);
  let invalid = 0, duplicates = 0, incomplete = 0;
  rows.forEach((row, i) => {
    let missing = false;
    headers.forEach((_, c) => { if (isEmpty(row[c])) { missingByColumn[c]++; missing = true; } });
    const k = key >= 0 ? norm(asText(row[key])) : JSON.stringify(headers.map((_, c) => asText(row[c]).trim().toLowerCase()));
    const duplicateOf = k ? seen.get(k) : undefined;
    if (duplicateOf === undefined && k) seen.set(k, i);
    const problems = recordProblems(headers, row, mappings, requiredColumns, dateOrder);
    if (problems.length) invalid++;
    if (duplicateOf !== undefined) duplicates++;
    if (missing) incomplete++;
    flags.push({ problems, duplicateOf, missing });
  });
  return { flags, stats: { total: rows.length, valid: rows.length - invalid, invalid, duplicates, incomplete, missingByColumn } };
}

function buildPlan(headers, row, mappings, options) {
  const plan = {};
  for (const m of mappings) {
    const i = headers.indexOf(m.column);
    if (i < 0) throw new Error(`Database column "${m.column}" was not found.`);
    (plan[m.sheet] ||= new Map()).set(m.cell, (kind) => toCellValue(row[i], m.type, kind, options));
  }
  return plan;
}
module.exports = { norm, tokenOf, personName, nameColumn, sanitize, fileBase, uniqueName, recordProblems, analyze, buildPlan };
~~~~

## electron/lib/refs.js

~~~~js
'use strict';
const colToNum = (c) => [...c].reduce((n, ch) => n * 26 + ch.charCodeAt(0) - 64, 0);
const numToCol = (n) => { let s = ''; while (n > 0) { n--; s = String.fromCharCode(65 + (n % 26)) + s; n = Math.floor(n / 26); } return s; };
function parseRef(ref) {
  const m = /^\$?([A-Z]{1,3})\$?([1-9]\d{0,6})$/.exec(ref || '');
  if (!m) return null;
  const col = colToNum(m[1]), row = Number(m[2]);
  return col <= 16384 && row <= 1048576 ? { col, row } : null;
}
function parseRange(range) {
  const [a, b] = String(range).split(':');
  const s = parseRef(a), e = parseRef(b || a);
  return s && e ? { r1: s.row, c1: s.col, r2: e.row, c2: e.col } : null;
}
const inRange = (p, r) => p.row >= r.r1 && p.row <= r.r2 && p.col >= r.c1 && p.col <= r.c2;
module.exports = { colToNum, numToCol, parseRef, parseRange, inRange };
~~~~

## electron/lib/suggest.js

~~~~js
'use strict';
const { numToCol, parseRef, inRange } = require('./refs');
const { norm } = require('./records');
const GROUPS = [
  ['full name', 'name', 'nom complet', 'nom et prenom', 'employee name', 'student name'],
  ['first name', 'prenom', 'given name'], ['last name', 'surname', 'family name', 'nom de famille', 'nom'],
  ['identification number', 'id number', 'id', 'national id', 'cin', 'numero d identite', 'matricule', 'employee id'],
  ['date of birth', 'birth date', 'dob', 'date de naissance'], ['place of birth', 'lieu de naissance'],
  ['address', 'home address', 'adresse'], ['city', 'town', 'ville'], ['phone', 'phone number', 'telephone', 'mobile', 'tel'],
  ['email', 'e mail', 'email address', 'courriel'], ['job title', 'position', 'function', 'fonction', 'poste'],
  ['department', 'service', 'departement'], ['salary', 'salaire'], ['hire date', 'date of hire', 'date d embauche'], ['nationality', 'nationalite'],
];
const group = (s) => GROUPS.findIndex((g) => g.includes(s));
function score(label, column) {
  if (label === column) return 1;
  const g = group(label);
  if (g >= 0 && g === group(column)) return 0.9;
  const a = new Set(label.split(' ')), b = new Set(column.split(' '));
  const common = [...a].filter((x) => b.has(x)).length;
  return common / new Set([...a, ...b]).size >= 0.6 ? 0.7 : 0;
}
const blank = (cell) => !cell || (!cell.f && /^[\s_.…:-]*$/.test(cell.t));

function suggest(sheets, columns) {
  const candidates = [];
  for (const sheet of sheets) {
    if (sheet.state !== 'visible') continue;
    const mergeAt = (row, col) => sheet.merges.find((m) => inRange({ row, col }, m));
    for (const [ref, cell] of Object.entries(sheet.cells)) {
      const label = norm(cell.t);
      if (!label || cell.f || label.length > 60) continue;
      const p = parseRef(ref), m = mergeAt(p.row, p.col);
      const spots = [[p.row, (m ? m.c2 : p.col) + 1, 0.02], [(m ? m.r2 : p.row) + 1, p.col, 0]];
      for (const column of columns) {
        const s = score(label, norm(column));
        if (!s) continue;
        for (const [row, col, bonus] of spots) {
          const tm = mergeAt(row, col);
          const target = tm ? `${numToCol(tm.c1)}${tm.r1}` : `${numToCol(col)}${row}`;
          if (blank(sheet.cells[target])) { candidates.push({ sheet: sheet.name, cell: target, column, label: cell.t, labelCell: ref, score: s + bonus }); break; }
        }
      }
    }
  }
  const usedCol = new Set(), usedCell = new Set();
  return candidates.sort((a, b) => b.score - a.score).filter((c) => {
    const k = `${c.sheet}!${c.cell}`;
    if (usedCol.has(c.column) || usedCell.has(k)) return false;
    usedCol.add(c.column); usedCell.add(k);
    return true;
  });
}
module.exports = { suggest };
~~~~

## electron/lib/values.js

~~~~js
'use strict';
// Database cells are stored as: string, or [kind, value, displayText] with kind n|d|b.
const isEmpty = (c) => c === undefined || c === null || (typeof c === 'string' && c.trim() === '');
const pad = (n) => String(n).padStart(2, '0');
const serialToDate = (s) => new Date(Math.round((s - 25569) * 86400000));
function formatDate(serial, order) {
  const d = serialToDate(serial), D = pad(d.getUTCDate()), M = pad(d.getUTCMonth() + 1), Y = d.getUTCFullYear();
  return order === 'MDY' ? `${M}/${D}/${Y}` : order === 'YMD' ? `${Y}-${M}-${D}` : `${D}/${M}/${Y}`;
}
function parseDate(text, order) {
  const s = String(text).trim();
  let y, m, d, x;
  if ((x = /^(\d{4})[-/.](\d{1,2})[-/.](\d{1,2})(?:[T ].*)?$/.exec(s))) [, y, m, d] = x.map(Number);
  else if ((x = /^(\d{1,2})[-/.](\d{1,2})[-/.](\d{4})$/.exec(s))) {
    const a = Number(x[1]), b = Number(x[2]); y = Number(x[3]);
    [d, m] = order === 'MDY' ? [b, a] : [a, b];
  } else return null;
  const t = Date.UTC(y, m - 1, d), check = new Date(t);
  if (y < 1900 || check.getUTCMonth() !== m - 1 || check.getUTCDate() !== d) return null;
  return t / 86400000 + 25569;
}
const asText = (c, order) => (isEmpty(c) ? '' : typeof c === 'string' ? c : c[0] === 'd' ? formatDate(c[1], order) : String(c[2]));
function asNumber(c) {
  if (Array.isArray(c)) return c[0] === 'n' ? c[1] : null;
  let s = String(c).trim().replace(/[\s\u00a0\u202f]/g, '');
  if (/^-?\d+,\d+$/.test(s)) s = s.replace(',', '.');
  return /^-?\d+(\.\d+)?$/.test(s) && s.replace(/\D/g, '').length <= 15 ? Number(s) : null;
}
function typeProblem(cell, type, order) {
  if (isEmpty(cell)) return null;
  if (type === 'number' && asNumber(cell) === null) return 'is not a number';
  if (type === 'date' && !(Array.isArray(cell) && cell[0] === 'd') && parseDate(asText(cell, order), order) === null) return 'is not a valid date';
  return null;
}
// Decides what goes into the target cell from the field type and the cell's own format.
function toCellValue(cell, type, styleKind, { dateOrder = 'DMY', date1904 = false } = {}) {
  if (isEmpty(cell)) return null;
  const text = { type: 'string', value: asText(cell, dateOrder) };
  if (type === 'text' || (type === 'auto' && styleKind === 'text')) return text;
  const serial = Array.isArray(cell) && cell[0] === 'd' ? cell[1] : parseDate(text.value, dateOrder);
  if (serial !== null && (type === 'date' || styleKind === 'date')) {
    return styleKind === 'date' ? { type: 'number', value: date1904 ? serial - 1462 : serial } : text;
  }
  if (Array.isArray(cell) && cell[0] === 'b') return { type: 'bool', value: cell[1] };
  const n = asNumber(cell);
  const leadingZero = /^-?0\d/.test(text.value.trim());
  if (n !== null && (type === 'number' || (styleKind === 'number' && !leadingZero) || (Array.isArray(cell) && cell[0] === 'n' && !leadingZero))) return { type: 'number', value: n };
  return text;
}
module.exports = { isEmpty, asText, asNumber, parseDate, formatDate, typeProblem, toCellValue };
~~~~

## electron/lib/workbook.js

~~~~js
'use strict';
// Template preservation engine: the .xlsx package is opened as a ZIP and ONLY the XML of
// mapped cells is rewritten. Styles, merges, images, charts, validations, print setup and
// every other part are copied through unchanged.
const JSZip = require('jszip');
const path = require('path').posix;
const { colToNum, numToCol, parseRef, parseRange, inRange } = require('./refs');

const decode = (s) => s.replace(/&(#x?[0-9a-fA-F]+|amp|lt|gt|quot|apos);/g, (_, e) =>
  e[0] === '#' ? String.fromCodePoint(e[1] === 'x' ? parseInt(e.slice(2), 16) : Number(e.slice(1)))
    : { amp: '&', lt: '<', gt: '>', quot: '"', apos: "'" }[e]);
const encode = (s) => String(s)
  .replace(/[\u0000-\u0008\u000B\u000C\u000E-\u001F\uFFFE\uFFFF]/g, '')
  .replace(/_x(?=[0-9a-fA-F]{4}_)/g, '_x005F_x')
  .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
const attr = (tag, name) => { const m = new RegExp(`(?:^|\\s)${name}\\s*=\\s*(?:"([^"]*)"|'([^']*)')`).exec(tag); return m ? decode(m[1] ?? m[2]) : undefined; };
const openTag = (xml) => xml.slice(0, xml.indexOf('>') + 1);
const elements = (xml, name) => xml.match(new RegExp(`<(?:[\\w]+:)?${name}(?=[\\s/>])[^>]*?(?:/>|>[\\s\\S]*?</(?:[\\w]+:)?${name}>)`, 'g')) || [];

const BUILTIN_DATE = new Set([14, 15, 16, 17, 18, 19, 20, 21, 22, 27, 30, 36, 45, 46, 47, 50, 57]);
const isDateCode = (code) => /[dmyhs]/i.test(code.replace(/"[^"]*"|\\.|\[[^\]]*\]|_.|\*./g, '').replace(/general/i, ''));
function styleKinds(stylesXml) {
  if (!stylesXml) return [];
  const custom = {};
  for (const n of elements(stylesXml, 'numFmt')) custom[attr(n, 'numFmtId')] = attr(n, 'formatCode') || '';
  const cellXfs = elements(stylesXml, 'cellXfs')[0] || '';
  return elements(cellXfs, 'xf').map((xf) => {
    const id = Number(attr(openTag(xf), 'numFmtId') || 0);
    if (id === 49 || custom[id] === '@') return 'text';
    if (id === 0) return 'general';
    if (custom[id] !== undefined) return isDateCode(custom[id]) ? 'date' : 'number';
    return BUILTIN_DATE.has(id) ? 'date' : 'number';
  });
}

async function openPackage(buffer) {
  if (buffer.length > 4 && buffer.readUInt32BE(0) === 0xd0cf11e0) throw new Error('This workbook is password-protected or is a legacy XLS file. Remove the password, or save it as .xlsx in Excel.');
  let zip;
  try { zip = await JSZip.loadAsync(buffer); } catch { throw new Error('The file is not a valid .xlsx workbook.'); }
  const text = async (p) => (zip.file(p) ? zip.file(p).async('string') : '');
  const wbXml = await text('xl/workbook.xml');
  if (!wbXml) throw new Error('Workbook structure not found (xl/workbook.xml).');
  const rels = {};
  for (const r of elements(await text('xl/_rels/workbook.xml.rels'), 'Relationship')) {
    const t = attr(r, 'Target');
    rels[attr(r, 'Id')] = t.startsWith('/') ? t.slice(1) : path.normalize(path.join('xl', t));
  }
  const sheets = elements(wbXml, 'sheet').map((s) => ({ name: attr(s, 'name'), state: attr(s, 'state') || 'visible', path: rels[attr(s, 'r:id') || attr(s, '\\w+:id')] }))
    .filter((s) => s.path && s.path.includes('worksheets/'));
  const date1904 = /date1904\s*=\s*"(1|true)"/.test(wbXml);
  return { zip, text, wbXml, sheets, date1904, styles: styleKinds(await text('xl/styles.xml')) };
}

// Splits <sheetData> into rows and cells, keeping the raw XML of each.
function splitSheet(xml) {
  const m = /<((?:\w+:)?)sheetData\s*(?:\/>|>([\s\S]*?)<\/(?:\w+:)?sheetData>)/.exec(xml);
  if (!m) throw new Error('Worksheet has no sheetData section.');
  let lastRow = 0;
  const rows = elements(m[2] || '', 'row').map((raw) => {
    const tag = openTag(raw);
    const r = Number(attr(tag, 'r') || lastRow + 1); lastRow = r;
    let lastCol = 0;
    const cells = elements(raw.slice(tag.length), 'c').map((cx) => {
      const ref = attr(openTag(cx), 'r');
      const col = ref ? parseRef(ref).col : lastCol + 1; lastCol = col;
      return { col, raw: cx };
    });
    return { r, tag, cells, raw, dirty: false };
  });
  return { prefix: m[1], rows, start: m.index, end: m.index + m[0].length };
}

const formulaInfo = (cellXml) => {
  const f = elements(cellXml, 'f')[0];
  if (!f) return null;
  const tag = openTag(f);
  return { shared: attr(tag, 't') === 'shared', array: attr(tag, 't') === 'array', ref: attr(tag, 'ref') };
};

// Structural facts used to reject unsafe targets before anything is written.
async function sheetFacts(pkg, sheet) {
  const xml = await pkg.text(sheet.path);
  const merges = elements(xml, 'mergeCell').map((m) => parseRange(attr(m, 'ref'))).filter(Boolean);
  const blocked = new Map(), formulas = new Set();
  for (const row of splitSheet(xml).rows) for (const c of row.cells) {
    const f = formulaInfo(c.raw);
    if (!f) continue;
    const ref = numToCol(c.col) + row.r;
    formulas.add(ref);
    if (f.array) blocked.set(ref, 'holds an array formula');
    else if (f.shared && f.ref && f.ref.includes(':')) blocked.set(ref, 'is the source of a shared formula used by other cells');
  }
  const relPath = path.join(path.dirname(sheet.path), '_rels', path.basename(sheet.path) + '.rels');
  for (const rel of elements(await pkg.text(relPath), 'Relationship')) {
    if (!/\/table$/.test(attr(rel, 'Type') || '')) continue;
    const table = await pkg.text(path.normalize(path.join(path.dirname(sheet.path), attr(rel, 'Target'))));
    const tag = openTag(elements(table, 'table')[0] || '');
    const range = parseRange(attr(tag, 'ref'));
    if (range && attr(tag, 'headerRowCount') !== '0')
      for (let c = range.c1; c <= range.c2; c++) blocked.set(numToCol(c) + range.r1, 'is an Excel table header');
  }
  return { merges, blocked, formulas };
}

function cellProblem(facts, ref) {
  const p = parseRef(ref);
  if (!p) return `"${ref}" is not a valid cell address`;
  const merge = facts.merges.find((m) => inRange(p, m));
  if (merge && (merge.r1 !== p.row || merge.c1 !== p.col)) return `${ref} is inside a merged area; use ${numToCol(merge.c1)}${merge.r1}`;
  if (facts.blocked.has(ref)) return `${ref} ${facts.blocked.get(ref)}`;
  return null;
}

function buildCell(prefix, ref, style, value) {
  const s = style ? ` s="${style}"` : '';
  const p = prefix;
  if (value === null) return `<${p}c r="${ref}"${s}/>`;
  if (value.type === 'number') return `<${p}c r="${ref}"${s}><${p}v>${value.value}</${p}v></${p}c>`;
  if (value.type === 'bool') return `<${p}c r="${ref}"${s} t="b"><${p}v>${value.value ? 1 : 0}</${p}v></${p}c>`;
  return `<${p}c r="${ref}"${s} t="inlineStr"><${p}is><${p}t xml:space="preserve">${encode(value.value.slice(0, 32767))}</${p}t></${p}is></${p}c>`;
}

// writes: Map<ref, (styleKind) => value|null>
function patchSheet(xml, writes, styles) {
  const sd = splitSheet(xml);
  const cols = elements(xml, 'col').map((c) => ({ min: +attr(c, 'min'), max: +attr(c, 'max'), style: attr(c, 'style') }));
  const removedFormulas = [];
  for (const [ref, make] of writes) {
    const { row: r, col } = parseRef(ref);
    let row = sd.rows.find((x) => x.r === r);
    if (!row) {
      row = { r, tag: `<${sd.prefix}row r="${r}">`, cells: [], dirty: true };
      const at = sd.rows.findIndex((x) => x.r > r);
      sd.rows.splice(at < 0 ? sd.rows.length : at, 0, row);
    }
    let cell = row.cells.find((x) => x.col === col);
    let style;
    if (cell) {
      style = attr(openTag(cell.raw), 's');
      if (formulaInfo(cell.raw)) removedFormulas.push(ref);
    } else {
      style = /customFormat\s*=\s*"(1|true)"/.test(row.tag) ? attr(row.tag, 's') : cols.find((c) => col >= c.min && col <= c.max)?.style;
      cell = { col };
      const at = row.cells.findIndex((x) => x.col > col);
      row.cells.splice(at < 0 ? row.cells.length : at, 0, cell);
    }
    cell.raw = buildCell(sd.prefix, ref, style, make(styles[Number(style || 0)] || 'general'));
    row.dirty = true;
  }
  const p = sd.prefix;
  let lastRow = 0;
  const body = sd.rows.map((row) => {
    const implicit = !attr(row.tag, 'r') && row.r !== lastRow + 1;
    lastRow = row.r;
    if (!row.dirty && !implicit) return row.raw;
    let tag = row.tag.replace(/\s+spans="[^"]*"/, '').replace(/\/?>$/, '>');
    if (!attr(tag, 'r')) tag = tag.replace(/row/, `row r="${row.r}"`);
    // cells without an explicit address keep their position once neighbours are inserted
    const cells = row.cells.map((c) => (attr(openTag(c.raw), 'r') ? c.raw : c.raw.replace(/^<((?:\w+:)?)c/, `<$1c r="${numToCol(c.col)}${row.r}"`)));
    return `${tag}${cells.join('')}</${p}row>`;
  }).join('');
  return { xml: xml.slice(0, sd.start) + `<${p}sheetData>${body}</${p}sheetData>` + xml.slice(sd.end), removedFormulas };
}

// plan: { sheetName: Map<ref, make> }. Always starts from a fresh copy of the master bytes.
async function fillTemplate(masterBuffer, plan) {
  const pkg = await openPackage(masterBuffer);
  const removed = [];
  const put = (name, data) => pkg.zip.file(name, data, { createFolders: false });
  for (const [name, writes] of Object.entries(plan)) {
    const index = pkg.sheets.findIndex((s) => s.name === name);
    if (index < 0) throw new Error(`Worksheet "${name}" does not exist in the template.`);
    const sheet = pkg.sheets[index];
    const facts = await sheetFacts(pkg, sheet);
    for (const ref of writes.keys()) { const problem = cellProblem(facts, ref); if (problem) throw new Error(`${name}: ${problem}`); }
    const out = patchSheet(await pkg.text(sheet.path), writes, pkg.styles);
    put(sheet.path, out.xml);
    const sheetId = attr(elements(pkg.wbXml, 'sheet').find((s) => attr(s, 'name') === name), 'sheetId');
    removed.push(...out.removedFormulas.map((ref) => ({ ref, sheetId })));
  }
  const chain = await pkg.text('xl/calcChain.xml');
  if (chain && removed.length) {
    let current = '';
    const next = chain.replace(/<c\s[^>]*\/>/g, (c) => { current = attr(c, 'i') || current; return removed.some((x) => x.ref === attr(c, 'r') && x.sheetId === current) ? '' : c; });
    if (/<c\s/.test(next)) put('xl/calcChain.xml', next);
    else {
      pkg.zip.remove('xl/calcChain.xml');
      put('[Content_Types].xml', (await pkg.text('[Content_Types].xml')).replace(/<Override[^>]*calcChain[^>]*\/>/, ''));
      put('xl/_rels/workbook.xml.rels', (await pkg.text('xl/_rels/workbook.xml.rels')).replace(/<Relationship[^>]*calcChain\.xml[^>]*\/>/, ''));
    }
  }
  // Ask Excel to recalculate formulas that depend on the inserted values.
  if (/<(\w+:)?calcPr/.test(pkg.wbXml))
    put('xl/workbook.xml', pkg.wbXml.replace(/<((?:\w+:)?)calcPr([^>]*?)(\/?)>/, (_, p, a, slash) => `<${p}calcPr${a.replace(/\s+fullCalcOnLoad="[^"]*"/, '')} fullCalcOnLoad="1"${slash}>`));
  return pkg.zip.generateAsync({ type: 'nodebuffer', compression: 'DEFLATE', compressionOptions: { level: 6 } });
}

// Re-opens a generated file and confirms every mapped cell exists.
async function verifyOutput(buffer, plan) {
  const zip = await JSZip.loadAsync(buffer, { checkCRC32: true });
  const pkg = await openPackage(buffer);
  if (!zip.file('[Content_Types].xml')) throw new Error('Output validation failed: package is incomplete.');
  for (const [name, writes] of Object.entries(plan)) {
    const rows = splitSheet(await pkg.text(pkg.sheets.find((s) => s.name === name).path)).rows;
    for (const ref of writes.keys()) {
      const { row, col } = parseRef(ref);
      if (!rows.find((r) => r.r === row)?.cells.some((c) => c.col === col)) throw new Error(`Output validation failed: ${name}!${ref} is missing.`);
    }
  }
}

async function inspectFeatures(buffer) {
  const pkg = await openPackage(buffer);
  const names = Object.keys(pkg.zip.files);
  const warnings = [];
  if (names.some((n) => /vbaProject/i.test(n))) warnings.push('The workbook contains VBA macros. Output is .xlsx, so macros will not run. Use a macro-free template.');
  if (names.some((n) => n.startsWith('_xmlsignatures'))) warnings.push('The workbook is digitally signed. The signature will no longer be valid on generated files.');
  if (names.some((n) => n.startsWith('xl/externalLinks/'))) warnings.push('The workbook links to external files. Links are kept but not refreshed.');
  if (names.some((n) => n.startsWith('xl/pivotTables/'))) warnings.push('Pivot tables are kept, but they need a manual refresh in Excel.');
  return { warnings, sheets: pkg.sheets.map(({ name, state }) => ({ name, state })), date1904: pkg.date1904 };
}

module.exports = { openPackage, sheetFacts, cellProblem, fillTemplate, verifyOutput, inspectFeatures };
~~~~

## electron/main.js

~~~~js
'use strict';
const { app, BrowserWindow, ipcMain, dialog, shell, session, Menu } = require('electron');
const fs = require('fs');
const path = require('path');
const crypto = require('crypto');
const { Worker } = require('worker_threads');
const { pathToFileURL } = require('url');
const { analyze, personName, buildPlan } = require('./lib/records');
const { asText } = require('./lib/values');
const { suggest } = require('./lib/suggest');
const { validateMappings } = require('./lib/generate');
const { openPackage } = require('./lib/workbook');
const { startPrint } = require('./lib/print');

const INDEX = path.join(__dirname, '..', 'dist', 'index.html');
let win, job = null, printJob = null, database = null;
const templateCache = new Map();
const approvedDirs = new Set();

// ---------- local JSON storage ----------
const dataDir = (...p) => path.join(app.getPath('userData'), 'data', ...p);
const readJson = (file, fallback) => { try { return JSON.parse(fs.readFileSync(file, 'utf8')); } catch { return fallback; } };
const writeJson = (file, value) => { fs.mkdirSync(path.dirname(file), { recursive: true }); fs.writeFileSync(file + '.tmp', JSON.stringify(value)); fs.renameSync(file + '.tmp', file); };
const list = (name) => readJson(dataDir(`${name}.json`), []);
const saveList = (name, value) => writeJson(dataDir(`${name}.json`), value);
const defaults = () => ({ outputDir: path.join(app.getPath('documents'), 'ExcelFlow Pro Output'), pattern: '{FULL_NAME}_{ID_NUMBER}', dateOrder: 'DMY', skipInvalid: true });
const settings = () => ({ ...defaults(), ...readJson(dataDir('settings.json'), {}) });

// ---------- validation ----------
const check = (ok, message = 'Invalid request.') => { if (!ok) throw new Error(message); };
const str = (v, max = 500) => { check(typeof v === 'string' && v.length <= max); return v; };
const id = (v) => { check(typeof v === 'string' && /^[0-9a-f-]{36}$/.test(v)); return v; };
const cleanMappings = (v) => {
  check(Array.isArray(v) && v.length <= 2000);
  return v.map((m) => {
    check(m && /^[A-Z]{1,3}[1-9]\d{0,6}$/.test(m.cell) && ['auto', 'text', 'number', 'date'].includes(m.type));
    return { sheet: str(m.sheet, 31), cell: m.cell, column: str(m.column), field: str(m.field || '', 100), required: !!m.required, type: m.type };
  });
};
const inputFile = (file, exts) => {
  str(file, 1000);
  check(path.isAbsolute(file) && exts.includes(path.extname(file).toLowerCase()), `Supported formats: ${exts.join(', ')}`);
  const st = fs.statSync(file);
  check(st.isFile() && st.size <= 100 * 1024 * 1024, 'The file is larger than 100 MB.');
  return file;
};

function runTask(task, ...args) {
  return new Promise((resolve, reject) => {
    const w = new Worker(path.join(__dirname, 'workers', 'task.js'), { workerData: { task, args }, resourceLimits: { maxOldGenerationSizeMb: 2048 } });
    w.once('message', (m) => (m.error ? reject(new Error(m.error)) : resolve(m.value)));
    w.once('error', reject);
    w.once('exit', (code) => code && reject(new Error('The file could not be processed (it may be too large).')));
  });
}

// ---------- templates ----------
const templateRecord = (tid) => { const t = list('templates').find((x) => x.id === id(tid)); check(t, 'Template not found.'); return t; };
const templatePath = (tid) => dataDir('templates', `${id(tid)}.xlsx`);
async function openTemplate(tid) {
  const record = templateRecord(tid);
  if (!templateCache.has(tid)) { templateCache.clear(); templateCache.set(tid, await runTask('template', templatePath(tid))); }
  return { ...record, ...templateCache.get(tid) };
}
async function addTemplate(file) {
  inputFile(file, ['.xlsx', '.xls']);
  const legacy = /\.xls$/i.test(file);
  if (legacy) {
    const { response } = await dialog.showMessageBox(win, { type: 'warning', buttons: ['Cancel', 'Convert anyway'], defaultId: 0, cancelId: 0, title: 'Legacy XLS template',
      message: 'Formatting will be lost if you convert this .xls file here.', detail: 'Fonts, colors, borders, images and print settings cannot be preserved. For a faithful result, open the file in Excel, choose Save As > Excel Workbook (.xlsx), and import that file instead.' });
    if (response !== 1) return null;
  }
  const tid = crypto.randomUUID();
  fs.mkdirSync(dataDir('templates'), { recursive: true });
  try {
    if (legacy) await runTask('convertXls', file, templatePath(tid)); else fs.copyFileSync(file, templatePath(tid));
    templateCache.clear();
    templateCache.set(tid, await runTask('template', templatePath(tid)));
  } catch (e) { fs.rmSync(templatePath(tid), { force: true }); throw e; }
  const record = { id: tid, name: path.basename(file), added: new Date().toISOString(), converted: legacy };
  saveList('templates', [record, ...list('templates')]);
  return openTemplate(tid);
}

// ---------- database ----------
const summary = () => database && { path: database.path, name: path.basename(database.path), sheets: database.sheets, sheet: database.sheet, headers: database.headers, total: database.rows.length };
async function loadDb(file, sheet) {
  inputFile(file, ['.xlsx', '.xls', '.csv']);
  const data = await runTask('database', file, sheet || '');
  database = { ...data, path: file };
  return summary();
}
const rules = (r = {}) => ({ mappings: cleanMappings(r.mappings || []), requiredColumns: (r.requiredColumns || []).map((c) => str(c)), keyColumn: str(r.keyColumn || ''), dateOrder: settings().dateOrder });

function queryRecords(q) {
  check(database, 'Import a database first.');
  const { headers, rows } = database;
  const { flags, stats } = analyze(headers, rows, rules(q.rules));
  const search = str(q.search || '', 200).toLowerCase();
  const order = settings().dateOrder;
  let indices = rows.map((_, i) => i);
  if (q.filter === 'invalid') indices = indices.filter((i) => flags[i].problems.length);
  if (q.filter === 'duplicate') indices = indices.filter((i) => flags[i].duplicateOf !== undefined);
  if (q.filter === 'missing') indices = indices.filter((i) => flags[i].missing);
  if (search) indices = indices.filter((i) => rows[i].some((c) => asText(c, order).toLowerCase().includes(search)));
  const s = headers.indexOf(q.sort);
  if (s >= 0) {
    const key = (i) => { const c = rows[i][s]; return Array.isArray(c) ? c[1] : c; };
    indices.sort((a, b) => (typeof key(a) === 'number' && typeof key(b) === 'number' ? key(a) - key(b) : String(key(a)).localeCompare(String(key(b)), undefined, { numeric: true })) * (q.desc ? -1 : 1));
  }
  const page = Math.max(0, Math.min(Number(q.page) || 0, Math.floor(Math.max(indices.length - 1, 0) / 50)));
  return { stats, page, matched: indices.length, ids: q.withIds ? indices : undefined,
    rows: indices.slice(page * 50, page * 50 + 50).map((i) => ({ index: i, ...flags[i], name: personName(headers, rows[i]), cells: headers.map((_, c) => asText(rows[i][c], order)) })) };
}

// ---------- generation ----------
async function startGeneration(req) {
  check(!job, 'A batch is already running.');
  check(database, 'Import a database first.');
  const t = templateRecord(req.templateId);
  const r = rules(req.rules);
  const outputDir = str(req.outputDir, 1000);
  check(approvedDirs.has(outputDir) || outputDir === settings().outputDir, 'Choose the output folder with the Browse button.');
  const pattern = str(req.pattern, 200);
  check(Array.isArray(req.indices) && req.indices.length, 'Select at least one record.');
  const indices = [...new Set(req.indices)].filter((i) => Number.isInteger(i) && i >= 0 && i < database.rows.length);
  const run = { id: crypto.randomUUID(), date: new Date().toISOString(), project: str(req.project || 'Untitled project', 120), template: t.name, database: path.basename(database.path), outputDir, total: indices.length, success: 0, failed: 0, skipped: 0, status: 'running', results: [] };
  const worker = new Worker(path.join(__dirname, 'workers', 'generate.js'), { workerData: { templatePath: templatePath(t.id), outputDir, headers: database.headers, rows: database.rows, indices, mappings: r.mappings, pattern, skipInvalid: !!req.skipInvalid, requiredColumns: r.requiredColumns, dateOrder: r.dateOrder } });
  job = { worker, run };
  let pending = [], timer = null;
  const flush = () => {
    clearTimeout(timer); timer = null;
    const { results, ...head } = run;
    win?.webContents.send('progress', { ...head, recent: pending.splice(0) });
  };
  const finish = (status, error) => {
    if (job?.run !== run) return;
    run.status = status; run.error = error;
    writeJson(dataDir('history', `${run.id}.json`), run);
    const { results, ...head } = run;
    saveList('history', [head, ...list('history')]);
    flush(); job = null;
  };
  worker.on('message', (m) => {
    if (m.type === 'result') {
      run.results.push(m.result); run[m.result.status]++; pending.push(m.result);
      timer ||= setTimeout(flush, 150);
    } else finish(m.status, m.error);
  });
  worker.on('error', (e) => finish('failed', e.message));
  worker.on('exit', () => finish('failed', 'The background process stopped unexpectedly.'));
  return { id: run.id };
}
const runDetail = (rid) => { const r = readJson(dataDir('history', `${id(rid)}.json`), null); check(r, 'Run not found.'); return r; };

// ---------- printing ----------
async function printFiles(req) {
  check(!printJob, 'A print job is already running.');
  const run = runDetail(req.runId);
  const ok = new Set(run.results.filter((r) => r.status === 'success').map((r) => r.file));
  check(Array.isArray(req.files) && req.files.length && req.files.every((f) => ok.has(f)), 'Select at least one generated file.');
  const names = [...new Set(req.files)].filter((f) => fs.existsSync(path.join(run.outputDir, f)));
  check(names.length, 'These files have been moved or deleted.');
  const copies = Number(req.copies);
  check(Number.isInteger(copies) && copies >= 1 && copies <= 20, 'Copies must be between 1 and 20.');
  const printer = str(req.printer || '', 300);
  check(!printer || (await win.webContents.getPrintersAsync()).some((p) => p.name === printer), 'Printer not found.');
  const { response } = await dialog.showMessageBox(win, { type: 'question', buttons: ['Cancel', 'Print'], defaultId: 0, cancelId: 0, title: 'Print documents',
    message: `Print ${names.length} document(s), ${copies} copy(ies) each?`, detail: `Printer: ${printer || 'Windows default printer'}` });
  if (response !== 1) return false;
  check(!printJob, 'A print job is already running.');
  const state = { total: names.length, printed: 0, failed: 0, errors: [], status: 'printing' };
  const send = () => win?.webContents.send('print-progress', state);
  send();
  printJob = startPrint({ files: names.map((f) => path.join(run.outputDir, f)), printer, copies, sheet: str(req.sheet || '', 31) }, (e) => {
    if (e.type === 'file') {
      if (e.ok) state.printed++; else { state.failed++; state.errors.push(`${names[e.index]}: ${e.message}`); }
    } else if (e.type === 'cancelled') state.status = 'cancelled';
    else {
      if (e.error) { state.status = 'failed'; state.errors.push(e.error); } else if (state.status === 'printing') state.status = 'completed';
      printJob = null;
    }
    send();
  });
  return true;
}

// ---------- IPC ----------
const handlers = {
  state: () => ({ settings: settings(), templates: list('templates'), projects: list('projects'), history: list('history'), database: summary(), running: !!job, version: app.getVersion() }),
  pickTemplate: async () => {
    const r = await dialog.showOpenDialog(win, { properties: ['openFile'], filters: [{ name: 'Excel template', extensions: ['xlsx', 'xls'] }] });
    return r.canceled ? null : addTemplate(r.filePaths[0]);
  },
  dropTemplate: (file) => addTemplate(file),
  openTemplate: (tid) => openTemplate(id(tid)),
  deleteTemplate: (tid) => { templateRecord(tid); check(!job, 'Wait for the current batch to finish.'); fs.rmSync(templatePath(tid), { force: true }); saveList('templates', list('templates').filter((t) => t.id !== tid)); templateCache.delete(tid); },
  pickDatabase: async () => {
    const r = await dialog.showOpenDialog(win, { properties: ['openFile'], filters: [{ name: 'Database', extensions: ['xlsx', 'xls', 'csv'] }] });
    return r.canceled ? null : loadDb(r.filePaths[0]);
  },
  dropDatabase: (file) => loadDb(file),
  databaseSheet: (sheet) => { check(database); return loadDb(database.path, str(sheet, 31)); },
  records: (q) => queryRecords(q || {}),
  suggest: async (tid, columns) => suggest((await openTemplate(tid)).preview, columns.map((c) => str(c))),
  validate: async (tid, mappings) => { templateRecord(tid); return validateMappings(fs.readFileSync(templatePath(tid)), cleanMappings(mappings)); },
  // Exactly what each mapped cell will contain for one record.
  livePreview: async (tid, mappings, index) => {
    check(database && Number.isInteger(index) && database.rows[index]);
    templateRecord(tid);
    const clean = cleanMappings(mappings).filter((m) => database.headers.includes(m.column));
    const { date1904 } = await openPackage(fs.readFileSync(templatePath(tid)));
    const order = settings().dateOrder;
    const plan = buildPlan(database.headers, database.rows[index], clean, { dateOrder: order, date1904 });
    const values = {};
    for (const [sheet, writes] of Object.entries(plan)) for (const [cell, make] of writes) {
      const m = clean.find((x) => x.sheet === sheet && x.cell === cell);
      const v = make('general');
      values[`${sheet}!${cell}`] = v ? asText(database.rows[index][database.headers.indexOf(m.column)], order) : '';
    }
    return { values, name: personName(database.headers, database.rows[index]) };
  },
  saveProject: (p) => {
    check(p && typeof p === 'object');
    const project = { id: p.id ? id(p.id) : crypto.randomUUID(), name: str(p.name, 120) || 'Untitled project', templateId: p.templateId ? id(p.templateId) : '', databasePath: database?.path || str(p.databasePath || '', 1000), databaseSheet: database?.sheet || '',
      mappings: cleanMappings(p.mappings || []), requiredColumns: (p.requiredColumns || []).map((c) => str(c)), keyColumn: str(p.keyColumn || ''), hiddenColumns: (p.hiddenColumns || []).map((c) => str(c)), pattern: str(p.pattern || '', 200), updated: new Date().toISOString() };
    saveList('projects', [project, ...list('projects').filter((x) => x.id !== project.id)]);
    return project;
  },
  openProject: async (pid) => {
    const project = list('projects').find((p) => p.id === id(pid));
    check(project, 'Project not found.');
    let warning = '';
    database = null;
    if (project.databasePath) try { await loadDb(project.databasePath, project.databaseSheet); } catch { warning = 'The database file of this project could not be opened. Import it again.'; }
    return { project, database: summary(), warning };
  },
  deleteProject: (pid) => saveList('projects', list('projects').filter((p) => p.id !== id(pid))),
  resetDatabase: () => { database = null; },
  pickFolder: async () => {
    const r = await dialog.showOpenDialog(win, { properties: ['openDirectory', 'createDirectory'] });
    if (r.canceled) return null;
    approvedDirs.add(r.filePaths[0]);
    return r.filePaths[0];
  },
  saveSettings: (s) => {
    const current = settings();
    const outputDir = str(s.outputDir, 1000);
    check(outputDir === current.outputDir || approvedDirs.has(outputDir));
    check(['DMY', 'MDY', 'YMD'].includes(s.dateOrder));
    writeJson(dataDir('settings.json'), { outputDir, pattern: str(s.pattern, 200), dateOrder: s.dateOrder, skipInvalid: !!s.skipInvalid });
    return settings();
  },
  start: startGeneration,
  control: (action) => {
    check(['pause', 'resume', 'cancel'].includes(action));
    if (job) { job.worker.postMessage(action); job.run.status = action === 'pause' ? 'paused' : 'running'; }
  },
  runDetail,
  printers: async () => (await win.webContents.getPrintersAsync()).map((p) => ({ name: p.name, label: p.displayName || p.name })),
  print: printFiles,
  cancelPrint: () => printJob?.cancel(),
  openOutput: async (rid, file) => {
    const run = runDetail(rid);
    if (!file) { const error = await shell.openPath(run.outputDir); check(!error, error); return; }
    check(run.results.some((r) => r.file === file && r.status === 'success'));
    const full = path.join(run.outputDir, file);
    check(fs.existsSync(full), 'This file has been moved or deleted.');
    const error = await shell.openPath(full); check(!error, error);
  },
  exportReport: async (rid) => {
    const run = runDetail(rid);
    const r = await dialog.showSaveDialog(win, { defaultPath: 'generation-report.csv', filters: [{ name: 'CSV', extensions: ['csv'] }] });
    if (r.canceled) return false;
    const q = (v) => { let s = String(v ?? ''); if (/^[=+\-@\t\r]/.test(s)) s = "'" + s; return `"${s.replace(/"/g, '""')}"`; };
    fs.writeFileSync(r.filePath, '\uFEFF' + [['Record', 'Name', 'Status', 'File', 'Message'], ...run.results.map((x) => [x.record, x.name, x.status, x.file, x.error])].map((l) => l.map(q).join(',')).join('\r\n'));
    return true;
  },
};

function createWindow() {
  win = new BrowserWindow({ width: 1440, height: 900, minWidth: 1100, minHeight: 700, backgroundColor: '#0b1533', title: 'ExcelFlow Pro', show: false,
    webPreferences: { preload: path.join(__dirname, 'preload.js'), contextIsolation: true, nodeIntegration: false, sandbox: true, webSecurity: true } });
  win.webContents.setWindowOpenHandler(() => ({ action: 'deny' }));
  win.webContents.on('will-navigate', (e) => e.preventDefault());
  win.once('ready-to-show', () => win.show());
  win.on('closed', () => { win = null; });
  win.loadFile(INDEX);
}

if (!app.requestSingleInstanceLock()) app.quit();
else {
  app.on('second-instance', () => { if (win) { if (win.isMinimized()) win.restore(); win.focus(); } });
  app.whenReady().then(() => {
    Menu.setApplicationMenu(null);
    // Offline guarantee: every network request from the app is cancelled.
    session.defaultSession.webRequest.onBeforeRequest((d, cb) => cb({ cancel: !/^(file|devtools|data):/.test(d.url) }));
    session.defaultSession.setPermissionRequestHandler((_w, _p, cb) => cb(false));
    const appUrl = pathToFileURL(INDEX).href;
    for (const [name, fn] of Object.entries(handlers)) ipcMain.handle(name, async (event, ...args) => {
      try {
        check(event.senderFrame?.url.split('#')[0] === appUrl, 'Untrusted sender.');
        return { ok: true, value: await fn(...args) };
      } catch (e) { return { ok: false, error: e.message }; }
    });
    createWindow();
  });
  app.on('before-quit', () => printJob?.cancel());
  app.on('window-all-closed', () => app.quit());
}
~~~~

## electron/preload.js

~~~~js
'use strict';
const { contextBridge, ipcRenderer, webUtils } = require('electron');
const channels = ['state', 'pickTemplate', 'openTemplate', 'deleteTemplate', 'pickDatabase', 'databaseSheet', 'records', 'suggest', 'validate', 'livePreview', 'saveProject', 'openProject', 'deleteProject', 'resetDatabase', 'pickFolder', 'saveSettings', 'start', 'control', 'runDetail', 'openOutput', 'exportReport', 'printers', 'print', 'cancelPrint'];
const call = async (channel, ...args) => {
  const r = await ipcRenderer.invoke(channel, ...args);
  if (!r.ok) throw new Error(r.error);
  return r.value;
};
const api = Object.fromEntries(channels.map((c) => [c, (...args) => call(c, ...args)]));
// The path is derived here from a real dropped File, so the page cannot invent one.
api.dropTemplate = (file) => call('dropTemplate', webUtils.getPathForFile(file));
api.dropDatabase = (file) => call('dropDatabase', webUtils.getPathForFile(file));
api.onProgress = (fn) => { const h = (_e, p) => fn(p); ipcRenderer.on('progress', h); return () => ipcRenderer.removeListener('progress', h); };
api.onPrintProgress = (fn) => { const h = (_e, p) => fn(p); ipcRenderer.on('print-progress', h); return () => ipcRenderer.removeListener('print-progress', h); };
contextBridge.exposeInMainWorld('excelflow', api);
~~~~

## electron/workers/generate.js

~~~~js
'use strict';
const { parentPort, workerData } = require('worker_threads');
const { generateBatch } = require('../lib/generate');
let paused = false, resume = null;
const control = {
  cancelled: false,
  wait: async () => { await new Promise(setImmediate); if (paused && !control.cancelled) await new Promise((r) => { resume = r; }); },
};
parentPort.on('message', (m) => {
  if (m === 'pause') paused = true;
  if (m === 'resume' || m === 'cancel') { paused = false; if (m === 'cancel') control.cancelled = true; resume?.(); resume = null; }
});
generateBatch(workerData, control, (result) => parentPort.postMessage({ type: 'result', result }))
  .then((status) => parentPort.postMessage({ type: 'done', status }))
  .catch((e) => parentPort.postMessage({ type: 'done', status: 'failed', error: e.message }))
  .finally(() => parentPort.close());
~~~~

## electron/workers/task.js

~~~~js
'use strict';
// One-shot worker for parsing, so large or malformed files never freeze the window.
const { parentPort, workerData: { task, args } } = require('worker_threads');
const fs = require('fs');
const tasks = {
  database: ([file, sheet]) => require('../lib/database').loadDatabase(file, sheet),
  async template([file]) {
    const buffer = fs.readFileSync(file);
    const info = await require('../lib/workbook').inspectFeatures(buffer);
    return { ...info, preview: await require('../lib/preview').previewTemplate(buffer) };
  },
  // Legacy .xls: converts values, formulas, merges and sizes. Visual styling cannot be carried over.
  convertXls([file, target]) {
    const XLSX = require('xlsx');
    const wb = XLSX.read(fs.readFileSync(file), { type: 'buffer', cellNF: true, cellStyles: true, cellFormula: true });
    fs.writeFileSync(target, XLSX.write(wb, { type: 'buffer', bookType: 'xlsx', cellStyles: true }));
    return true;
  },
};
Promise.resolve().then(() => tasks[task](args))
  .then((value) => parentPort.postMessage({ value }))
  .catch((e) => parentPort.postMessage({ error: e.message }));
~~~~

## src/App.jsx

~~~~jsx
import { useCallback, useEffect, useRef, useState } from 'react';
import { LayoutDashboard, FilePlus2, FileSpreadsheet, DatabaseZap, MousePointerClick, Eye, Play, FolderOpen, History, Settings, LifeBuoy, Printer, X, Save, Loader2 } from 'lucide-react';
import { api, Ctx } from './ui.jsx';
import { Dashboard, NewProject, Templates, DataImport } from './pages/setup.jsx';
import { Mapping, Preview } from './pages/mapping.jsx';
import { PrintPage } from './pages/print.jsx';
import { Generate, Files, HistoryPage, SettingsPage, Help } from './pages/run.jsx';

const NAV = [
  ['Dashboard', LayoutDashboard, Dashboard], ['New Project', FilePlus2, NewProject], ['Excel Template Manager', FileSpreadsheet, Templates],
  ['Data Import', DatabaseZap, DataImport], ['Smart Cell Mapping', MousePointerClick, Mapping], ['Template Preview', Eye, Preview],
  ['Generate Documents', Play, Generate], ['Generated Files', FolderOpen, Files], ['Print Documents', Printer, PrintPage], ['Processing History', History, HistoryPage],
  ['Settings', Settings, SettingsPage], ['Help & Support', LifeBuoy, Help],
];
const blankProject = () => ({ id: '', name: 'Untitled project', templateId: '', mappings: [], requiredColumns: [], keyColumn: '', pattern: '' });

export default function App() {
  const [page, setPage] = useState('Dashboard');
  const [store, setStore] = useState(null);
  const [project, setProject] = useState(blankProject);
  const [template, setTemplate] = useState(null);
  const [database, setDatabase] = useState(null);
  const [selection, setSelection] = useState(null); // null = all records
  const [progress, setProgress] = useState(null);
  const [recent, setRecent] = useState([]);
  const [printing, setPrinting] = useState(null);
  const [toast, setToast] = useState(null);
  const [busy, setBusy] = useState(0);
  const timer = useRef();

  const notify = useCallback((message, error) => {
    clearTimeout(timer.current);
    setToast({ message, error });
    timer.current = setTimeout(() => setToast(null), error ? 9000 : 3500);
  }, []);
  // Runs a backend call with a spinner and a readable error message.
  const run = useCallback(async (fn) => {
    setBusy((n) => n + 1);
    try { return await fn(); } catch (e) { notify(e.message, true); return undefined; } finally { setBusy((n) => n - 1); }
  }, [notify]);
  const refresh = useCallback(async () => { const s = await api.state(); setStore(s); setDatabase(s.database); return s; }, []);

  useEffect(() => { run(refresh); }, [run, refresh]);
  useEffect(() => api.onProgress((p) => {
    const { recent: items, ...head } = p;
    setProgress(head);
    setRecent((old) => [...items.slice().reverse(), ...old].slice(0, 200));
    if (!['running', 'paused'].includes(p.status)) refresh();
  }), [refresh]);
  useEffect(() => api.onPrintProgress((p) => setPrinting(p)), []);
  useEffect(() => {
    const stop = (e) => e.preventDefault(); // dropping outside a drop zone must do nothing
    window.addEventListener('dragover', stop); window.addEventListener('drop', stop);
    return () => { window.removeEventListener('dragover', stop); window.removeEventListener('drop', stop); };
  }, []);

  const update = (patch) => setProject((p) => ({ ...p, ...patch }));
  const useTemplate = (t) => { if (!t) return; setTemplate(t); setProject((p) => ({ ...p, templateId: t.id, mappings: p.templateId === t.id ? p.mappings : p.mappings.filter((m) => t.sheets.some((s) => s.name === m.sheet)) })); };
  const useDatabase = (d) => { if (!d) return; setDatabase(d); setSelection(null); };
  const save = () => run(async () => { const saved = await api.saveProject(project); setProject(saved); await refresh(); notify('Project saved.'); });
  const newProject = (name) => run(async () => { await api.resetDatabase(); setDatabase(null); setTemplate(null); setSelection(null); setProject({ ...blankProject(), name: name || 'Untitled project' }); });
  const openProject = (id) => run(async () => {
    const r = await api.openProject(id);
    setProject(r.project); setDatabase(r.database); setSelection(null);
    setTemplate(r.project.templateId ? await api.openTemplate(r.project.templateId).catch(() => null) : null);
    if (r.warning) notify(r.warning, true);
    setPage('Smart Cell Mapping');
  });

  if (!store) return <div className="grid h-full place-items-center text-slate-500">Loading…</div>;
  const Page = NAV.find((n) => n[0] === page)[2];
  const rules = { mappings: project.mappings, requiredColumns: project.requiredColumns, keyColumn: project.keyColumn };
  return (
    <Ctx.Provider value={{ store, refresh, project, update, template, useTemplate, setTemplate, database, useDatabase, selection, setSelection, rules, progress, recent, setRecent, setProgress, run, notify, go: setPage, save, newProject, openProject, printing }}>
      <div className="flex h-full">
        <aside className="flex w-60 shrink-0 flex-col bg-[#0b1533] text-slate-300">
          <div className="flex items-center gap-3 px-5 py-5">
            <div className="grid h-9 w-9 place-items-center rounded-xl bg-gradient-to-br from-blue-500 to-violet-600 text-white"><FileSpreadsheet size={20} /></div>
            <div><div className="font-bold text-white">ExcelFlow Pro</div><div className="text-[11px] text-slate-400">Offline · v{store.version}</div></div>
          </div>
          <nav className="flex-1 space-y-0.5 overflow-y-auto px-3">
            {NAV.map(([name, Icon]) => (
              <button key={name} onClick={() => setPage(name)} className={`flex w-full cursor-pointer items-center gap-3 rounded-lg px-3 py-2.5 text-sm transition ${page === name ? 'bg-gradient-to-r from-blue-600 to-violet-600 font-semibold text-white' : 'hover:bg-white/10'}`}>
                <Icon size={17} />{name}
              </button>
            ))}
          </nav>
          {progress && ['running', 'paused'].includes(progress.status) && (
            <button onClick={() => setPage('Generate Documents')} className="m-3 cursor-pointer rounded-lg bg-white/10 p-3 text-left text-xs">
              <div className="mb-1">Generating… {progress.success + progress.failed + progress.skipped}/{progress.total}</div>
              <div className="h-1.5 rounded bg-white/20"><div className="h-full rounded bg-emerald-400" style={{ width: `${((progress.success + progress.failed + progress.skipped) / progress.total) * 100}%` }} /></div>
            </button>
          )}
        </aside>
        <main className="flex min-w-0 flex-1 flex-col">
          <header className="flex items-center justify-between gap-4 border-b border-slate-200 bg-white px-7 py-3">
            <h1 className="text-lg font-bold">{page}</h1>
            <div className="flex items-center gap-2">
              {busy > 0 && <Loader2 className="animate-spin text-violet-600" size={18} />}
              <input aria-label="Project name" className="input !w-56" value={project.name} maxLength={120} onChange={(e) => update({ name: e.target.value })} />
              <button className="btn" onClick={save}><Save size={15} />Save project</button>
            </div>
          </header>
          <div key={page} className="page flex min-h-0 flex-1 flex-col gap-5 overflow-auto p-7"><Page /></div>
        </main>
      </div>
      {toast && (
        <div role="status" className={`fixed right-5 bottom-5 z-50 flex max-w-md items-start gap-3 rounded-xl px-4 py-3 text-sm text-white shadow-xl ${toast.error ? 'bg-rose-600' : 'bg-emerald-600'}`}>
          <span className="select-text">{toast.message}</span><button aria-label="Dismiss" onClick={() => setToast(null)}><X size={16} /></button>
        </div>
      )}
    </Ctx.Provider>
  );
}
~~~~

## src/components/Grid.jsx

~~~~jsx
import { useMemo, useState } from 'react';

const letter = (n) => { let s = ''; while (n > 0) { n--; s = String.fromCharCode(65 + (n % 26)) + s; n = Math.floor(n / 26); } return s; };

// Spreadsheet preview. marks: {ref: {label, value}}
export default function Grid({ sheet, selected, onSelect, marks = {}, showHidden = true }) {
  const [zoom, setZoom] = useState(1);
  const { spans, covered } = useMemo(() => {
    const spans = {}, covered = new Set();
    for (const m of sheet.merges) {
      spans[letter(m.c1) + m.r1] = { rowSpan: Math.min(m.r2, sheet.rows) - m.r1 + 1, colSpan: Math.min(m.c2, sheet.cols) - m.c1 + 1 };
      for (let r = m.r1; r <= m.r2; r++) for (let c = m.c1; c <= m.c2; c++) if (r !== m.r1 || c !== m.c1) covered.add(letter(c) + r);
    }
    return { spans, covered };
  }, [sheet]);
  const cols = [...Array(sheet.cols)].map((_, i) => i + 1).filter((c) => showHidden || !sheet.hiddenCols.includes(c));
  const rows = [...Array(sheet.rows)].map((_, i) => i + 1).filter((r) => showHidden || !sheet.hiddenRows.includes(r));
  const head = 'border border-slate-200 bg-slate-100 text-center text-[11px] font-medium text-slate-500';
  return (
    <div className="flex min-h-0 flex-1 flex-col overflow-hidden rounded-xl border border-slate-200 bg-white">
      <div className="min-h-0 flex-1 overflow-auto">
        <table style={{ tableLayout: 'fixed', borderCollapse: 'collapse', zoom, width: 44 + cols.reduce((n, c) => n + sheet.widths[c - 1], 0) }}>
          <colgroup><col style={{ width: 44 }} />{cols.map((c) => <col key={c} style={{ width: sheet.widths[c - 1] }} />)}</colgroup>
          <thead><tr style={{ height: 22 }}><th className={head} />{cols.map((c) => <th key={c} className={`${head} sticky top-0 z-10`}>{letter(c)}{sheet.hiddenCols.includes(c) ? ' (hidden)' : ''}</th>)}</tr></thead>
          <tbody>
            {rows.map((r) => (
              <tr key={r} style={{ height: sheet.heights[r - 1] }}>
                <th className={`${head} sticky left-0`} title={sheet.hiddenRows.includes(r) ? 'Hidden row' : undefined}>{r}{sheet.hiddenRows.includes(r) ? '*' : ''}</th>
                {cols.map((c) => {
                  const ref = letter(c) + r;
                  if (covered.has(ref)) return null;
                  const cell = sheet.cells[ref], mark = marks[ref];
                  return (
                    <td key={ref} data-ref={ref} {...spans[ref]} onClick={() => onSelect?.(ref)} title={ref + (cell?.f ? `  =${cell.f}` : '')}
                      className={`relative cursor-cell overflow-hidden border border-slate-200 px-1 text-[13px] leading-tight whitespace-nowrap ${sheet.hiddenCols.includes(c) || sheet.hiddenRows.includes(r) ? 'opacity-40' : ''}`}
                      style={{ ...cell?.style, ...(mark ? { background: '#ede9fe' } : null), ...(selected === ref ? { outline: '2.5px solid #7c3aed', outlineOffset: -2 } : null) }}>
                      {mark ? (mark.value !== undefined ? <span style={{ color: '#5b21b6' }}>{mark.value}</span> : <span className="rounded bg-violet-600 px-1.5 text-[11px] font-semibold text-white not-italic">{mark.label}</span>) : cell?.t}
                    </td>
                  );
                })}
              </tr>
            ))}
          </tbody>
        </table>
      </div>
      <div className="flex items-center justify-between border-t border-slate-200 px-3 py-1 text-xs text-slate-500">
        <span>{sheet.merges.length} merged area(s){sheet.truncated ? ' · preview limited to the first 200 rows and 52 columns' : ''}</span>
        <label className="flex items-center gap-2">Zoom <input type="range" min="0.6" max="1.6" step="0.1" value={zoom} onChange={(e) => setZoom(Number(e.target.value))} />{Math.round(zoom * 100)}%</label>
      </div>
    </div>
  );
}

export const SheetTabs = ({ sheets, active, onChange }) => (
  <div className="flex flex-wrap gap-1">
    {sheets.map((s) => <button key={s.name} onClick={() => onChange(s.name)} className={`btn !py-1 ${active === s.name ? 'btn-primary' : ''}`}>{s.name}{s.state !== 'visible' ? ' (hidden)' : ''}</button>)}
  </div>
);
~~~~

## src/main.jsx

~~~~jsx
import { createRoot } from 'react-dom/client';
import App from './App.jsx';
import './styles.css';
createRoot(document.getElementById('root')).render(<App />);
~~~~

## src/pages/mapping.jsx

~~~~jsx
import { useEffect, useState } from 'react';
import { Wand2, Trash2, CheckCircle2, ChevronLeft, ChevronRight } from 'lucide-react';
import { api, useApp, Card, Badge, Empty } from '../ui.jsx';
import Grid, { SheetTabs } from '../components/Grid.jsx';

const Missing = () => { const { template, go } = useApp(); return <Empty action={<button className="btn btn-primary" onClick={() => go(template ? 'Data Import' : 'Excel Template Manager')}>{template ? 'Import a database' : 'Choose a template'}</button>}>A template and a database are needed for this step.</Empty>; };
// A date- or number-formatted target gets that type, so bad values are reported as invalid.
const typeFor = (sheets, sheet, cell) => {
  const nf = sheets.find((s) => s.name === sheet)?.cells[cell]?.nf || '';
  const code = nf.replace(/"[^"]*"|\[[^\]]*\]|\\./g, '').replace(/general/i, '');
  return /[dmy]/i.test(code) ? 'date' : /[0#]/.test(code) ? 'number' : 'auto';
};
const sameSpot = (a, sheet, cell) => a.sheet === sheet && a.cell === cell;

export function Mapping() {
  const { template, database, project, update, run, notify, go } = useApp();
  const [active, setActive] = useState('');
  const [cell, setCell] = useState('');
  const [suggestions, setSuggestions] = useState([]);
  const [errors, setErrors] = useState(null);
  const sheet = template?.preview.find((s) => s.name === active) || template?.preview[0];
  useEffect(() => {
    if (template && database) run(async () => setSuggestions(await api.suggest(template.id, database.headers)));
  }, [template?.id, database?.path, database?.sheet]); // eslint-disable-line
  if (!template || !database) return <Missing />;

  const mappings = project.mappings;
  const current = mappings.find((m) => sameSpot(m, sheet.name, cell));
  const marks = Object.fromEntries(mappings.filter((m) => m.sheet === sheet.name).map((m) => [m.cell, { label: m.field || m.column }]));
  const set = (next) => { update({ mappings: next }); setErrors(null); };
  const assign = (column) => {
    if (!column) return set(mappings.filter((m) => !sameSpot(m, sheet.name, cell)));
    const entry = { sheet: sheet.name, cell, column, field: current?.field || '', required: current?.required || false, type: current?.type || typeFor(template.preview, sheet.name, cell) };
    return set(current ? mappings.map((m) => (m === current ? entry : m)) : [...mappings, entry]);
  };
  const patch = (target, p) => set(mappings.map((m) => (m === target ? { ...m, ...p } : m)));
  const pending = suggestions.filter((s) => !mappings.some((m) => m.column === s.column || sameSpot(m, s.sheet, s.cell)));
  const accept = (list) => set([...mappings, ...list.map((s) => ({ sheet: s.sheet, cell: s.cell, column: s.column, field: '', required: false, type: typeFor(template.preview, s.sheet, s.cell) }))]);
  const click = (ref) => setCell(ref);
  const info = sheet.cells[cell];
  const unused = database.headers.filter((h) => !mappings.some((m) => m.column === h));
  const validate = () => run(async () => { const e = await api.validate(template.id, mappings); const lost = mappings.filter((m) => !database.headers.includes(m.column)).map((m) => `Column "${m.column}" is not in this database.`); setErrors([...e, ...lost]); if (!e.length && !lost.length) notify('Mapping is valid.'); });

  return (
    <div className="flex min-h-0 flex-1 gap-5">
      <div className="flex min-w-0 flex-1 flex-col gap-3">
        <SheetTabs sheets={template.preview} active={sheet.name} onChange={(n) => { setActive(n); setCell(''); }} />
        <Grid sheet={sheet} selected={cell} onSelect={click} marks={marks} />
      </div>
      <div className="flex w-80 shrink-0 flex-col gap-4 overflow-auto">
        <Card title={cell ? `Cell ${cell}` : 'Select a cell'}>
          {!cell && <p className="text-sm text-slate-500">Click any cell, then choose the database column that fills it.</p>}
          {cell && (
            <>
              <div className="mb-3 rounded-lg bg-slate-50 p-2 text-sm"><span className="label">Current content</span>{info?.f ? `=${info.f}` : info?.t || <span className="text-slate-400">Empty</span>}</div>
              {info?.f && current && <p className="mb-2 text-xs text-amber-700">This cell holds a formula. The mapped value will replace it in generated files.</p>}
              <label className="label" htmlFor="col">Database column</label>
              <select id="col" className="input" value={current?.column || ''} onChange={(e) => assign(e.target.value)}>
                <option value="">Not assigned</option>{database.headers.map((h) => <option key={h}>{h}</option>)}
              </select>
              {current && (
                <>
                  <label className="label mt-3">Custom field name</label><input className="input" value={current.field} maxLength={100} placeholder={current.column} onChange={(e) => patch(current, { field: e.target.value })} />
                  <label className="label mt-3">Write as</label>
                  <select className="input" value={current.type} onChange={(e) => patch(current, { type: e.target.value })}><option value="auto">Automatic (follows cell format)</option><option value="text">Text</option><option value="number">Number</option><option value="date">Date</option></select>
                  <label className="mt-3 flex items-center gap-2 text-sm"><input type="checkbox" checked={current.required} onChange={(e) => patch(current, { required: e.target.checked })} />Required field</label>
                  <button className="btn mt-3 w-full" onClick={() => assign('')}><Trash2 size={14} />Remove assignment</button>
                </>
              )}
            </>
          )}
        </Card>
        {pending.length > 0 && (
          <Card title="Suggestions" actions={<button className="btn !py-1" onClick={() => accept(pending)}><Wand2 size={14} />Accept all</button>}>
            {pending.map((s) => (
              <div key={s.column} className="flex items-center justify-between gap-2 border-t border-slate-100 py-1.5 text-sm">
                <span><b>{s.column}</b> → {s.cell}<span className="block text-xs text-slate-500">next to “{s.label}” on {s.sheet}</span></span>
                <button className="btn !py-1" onClick={() => accept([s])}>Accept</button>
              </div>
            ))}
          </Card>
        )}
        <Card title={`Assigned fields (${mappings.length})`}>
          {mappings.map((m) => (
            <div key={m.sheet + m.cell} className="flex items-center justify-between gap-2 border-t border-slate-100 py-1.5 text-sm">
              <button className="cursor-pointer text-left" onClick={() => { setActive(m.sheet); setCell(m.cell); }}>{m.field || m.column} {m.required && <Badge tone="violet">required</Badge>}<span className="block text-xs text-slate-500">{m.sheet}!{m.cell}</span></button>
              <button aria-label="Remove" className="btn !px-2 !py-1" onClick={() => set(mappings.filter((x) => x !== m))}><Trash2 size={13} /></button>
            </div>
          ))}
          {unused.length > 0 && <p className="mt-2 text-xs text-slate-500">Not mapped: {unused.join(', ')}</p>}
          {errors?.map((e) => <p key={e} className="mt-2 text-sm text-rose-600">{e}</p>)}
          {errors && !errors.length && <p className="mt-2 flex items-center gap-1 text-sm text-emerald-600"><CheckCircle2 size={15} />No conflicts found.</p>}
          <div className="mt-3 flex gap-2"><button className="btn" disabled={!mappings.length} onClick={validate}>Validate</button><button className="btn btn-primary flex-1" disabled={!mappings.length} onClick={() => go('Template Preview')}>Preview</button></div>
        </Card>
      </div>
    </div>
  );
}

export function Preview() {
  const { template, database, project, run, go } = useApp();
  const [index, setIndex] = useState(0);
  const [data, setData] = useState(null);
  const [active, setActive] = useState('');
  useEffect(() => {
    if (template && database) run(async () => setData(await api.livePreview(template.id, project.mappings, Math.min(index, database.total - 1))));
  }, [template?.id, database?.path, index, JSON.stringify(project.mappings)]); // eslint-disable-line
  if (!template || !database) return <Missing />;
  const sheet = template.preview.find((s) => s.name === active) || template.preview[0];
  const marks = Object.fromEntries(Object.entries(data?.values || {}).filter(([k]) => k.startsWith(`${sheet.name}!`)).map(([k, v]) => [k.slice(sheet.name.length + 1), { value: v }]));
  return (
    <>
      <div className="flex items-center justify-between gap-3">
        <SheetTabs sheets={template.preview} active={sheet.name} onChange={setActive} />
        <div className="flex items-center gap-2 text-sm">
          <button aria-label="Previous record" className="btn !py-1" disabled={index <= 0} onClick={() => setIndex(index - 1)}><ChevronLeft size={16} /></button>
          Record <input type="number" className="input !w-20" min={1} max={database.total} value={index + 1} onChange={(e) => setIndex(Math.max(0, Math.min(database.total - 1, Number(e.target.value) - 1 || 0)))} /> of {database.total}
          <button aria-label="Next record" className="btn !py-1" disabled={index >= database.total - 1} onClick={() => setIndex(index + 1)}><ChevronRight size={16} /></button>
          <b>{data?.name}</b>
          <button className="btn btn-primary" onClick={() => go('Generate Documents')}>Continue</button>
        </div>
      </div>
      <Grid sheet={sheet} marks={marks} showHidden={false} />
      <p className="text-xs text-slate-500">Inserted values are shown in violet. This screen approximates the layout; generated files keep the template’s real formatting, images and print settings.</p>
    </>
  );
}
~~~~

## src/pages/print.jsx

~~~~jsx
import { useEffect, useState } from 'react';
import { Printer, Square } from 'lucide-react';
import { api, useApp, Card, Badge, Empty, statusTone } from '../ui.jsx';

export function PrintPage() {
  const { store, template, run, printing } = useApp();
  const [id, setId] = useState(store.history.find((r) => r.success)?.id || '');
  const [files, setFiles] = useState([]);
  const [picked, setPicked] = useState(new Set());
  const [printers, setPrinters] = useState([]);
  const [printer, setPrinter] = useState('');
  const [copies, setCopies] = useState(1);
  const [sheet, setSheet] = useState('');
  useEffect(() => { run(async () => setPrinters(await api.printers())); }, [run]);
  useEffect(() => {
    if (!id) return;
    run(async () => {
      const list = (await api.runDetail(id)).results.filter((r) => r.status === 'success');
      setFiles(list); setPicked(new Set(list.map((r) => r.file)));
    });
  }, [id, run]);
  const batches = store.history.filter((r) => r.success);
  if (!batches.length) return <Empty>Generate documents first, then print them here.</Empty>;
  const busy = printing?.status === 'printing';
  const sheets = template && store.history.find((r) => r.id === id)?.template === template.name ? template.sheets : [];
  const toggle = (f) => { const next = new Set(picked); next.has(f) ? next.delete(f) : next.add(f); setPicked(next); };
  return (
    <>
      <Card title="Print settings">
        <div className="grid grid-cols-2 gap-4">
          <div><label className="label">Batch</label><select className="input" value={id} onChange={(e) => { setId(e.target.value); setSheet(''); }}>{batches.map((r) => <option key={r.id} value={r.id}>{r.project} · {new Date(r.date).toLocaleString('en-GB')} · {r.success} files</option>)}</select></div>
          <div><label className="label">Printer</label><select className="input" value={printer} onChange={(e) => setPrinter(e.target.value)}><option value="">Windows default printer</option>{printers.map((p) => <option key={p.name} value={p.name}>{p.label}</option>)}</select></div>
          <div><label className="label">Sheet to print</label><select className="input" value={sheet} onChange={(e) => setSheet(e.target.value)}><option value="">All sheets</option>{sheets.filter((s) => s.state === 'visible').map((s) => <option key={s.name}>{s.name}</option>)}</select></div>
          <div><label className="label">Copies per document</label><input className="input" type="number" min={1} max={20} value={copies} onChange={(e) => setCopies(Math.max(1, Math.min(20, Math.floor(Number(e.target.value)) || 1)))} /></div>
        </div>
        <div className="mt-4 flex items-center gap-3">
          <button className="btn btn-primary !px-6" disabled={busy || !picked.size} onClick={() => run(() => api.print({ runId: id, files: [...picked], printer, copies, sheet }))}><Printer size={16} />Print {picked.size} document(s)</button>
          {busy && <button className="btn" onClick={() => run(() => api.cancelPrint())}><Square size={14} />Stop after current file</button>}
          <span className="text-sm text-slate-500">Requires Microsoft Excel. Page setup and print area come from your template.</span>
        </div>
        {printing && (
          <div className="mt-4 text-sm">
            <Badge tone={statusTone(printing.status)}>{printing.status}</Badge> {printing.printed} of {printing.total} sent to the printer{printing.failed ? `, ${printing.failed} failed` : ''}
            {printing.errors.slice(0, 10).map((e) => <p key={e} className="mt-1 text-rose-600 select-text">{e}</p>)}
          </div>
        )}
      </Card>
      <Card title={`Documents (${files.length})`} actions={<><button className="btn !py-1" onClick={() => setPicked(new Set(files.map((f) => f.file)))}>Select all</button><button className="btn !py-1" onClick={() => setPicked(new Set())}>Clear</button></>}>
        <div className="max-h-96 overflow-auto">
          <table className="data"><thead><tr><th /><th>Person</th><th>File</th></tr></thead><tbody>
            {files.map((f) => <tr key={f.file}><td><input type="checkbox" aria-label={`Print ${f.file}`} checked={picked.has(f.file)} onChange={() => toggle(f.file)} /></td><td>{f.name}</td><td>{f.file}</td></tr>)}
          </tbody></table>
        </div>
      </Card>
    </>
  );
}
~~~~

## src/pages/run.jsx

~~~~jsx
import { useEffect, useState } from 'react';
import { Play, Pause, Square, FolderOpen, Download, FileSpreadsheet } from 'lucide-react';
import { api, useApp, Card, Badge, Stat, Empty, statusTone } from '../ui.jsx';

const Results = ({ rows, onOpen }) => (
  <div className="max-h-96 overflow-auto rounded-xl border border-slate-200">
    <table className="data"><thead><tr><th>Record</th><th>Person</th><th>Status</th><th>File</th><th>Message</th></tr></thead><tbody>
      {rows.map((r) => <tr key={r.record}><td>{r.record}</td><td>{r.name}</td><td><Badge tone={statusTone(r.status)}>{r.status}</Badge></td>
        <td>{r.file && onOpen ? <button className="cursor-pointer text-violet-700 underline" onClick={() => onOpen(r.file)}>{r.file}</button> : r.file}</td><td title={r.error} className="text-slate-500">{r.error}</td></tr>)}
    </tbody></table>
  </div>
);

export function Generate() {
  const { store, project, update, template, database, selection, rules, progress, recent, setRecent, setProgress, run, go } = useApp();
  const [outputDir, setOutputDir] = useState(store.settings.outputDir);
  const [skipInvalid, setSkip] = useState(store.settings.skipInvalid);
  const pattern = project.pattern || store.settings.pattern;
  const running = progress && ['running', 'paused'].includes(progress.status);
  const count = selection === null ? database?.total || 0 : selection.length;
  const ready = template && database && project.mappings.length && count;
  const start = () => run(async () => {
    const indices = selection ?? [...Array(database.total).keys()];
    setRecent([]); setProgress({ status: 'running', total: indices.length, success: 0, failed: 0, skipped: 0 });
    try { await api.start({ templateId: template.id, project: project.name, rules, outputDir, pattern, skipInvalid, indices }); } catch (e) { setProgress(null); throw e; }
  });
  const done = progress ? progress.success + progress.failed + progress.skipped : 0;
  const token = (h) => `{${h.normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/[^\p{L}\p{N}]+/gu, '_').replace(/^_|_$/g, '').toUpperCase()}}`;
  return (
    <>
      <Card title="Output">
        <label className="label">Output folder</label>
        <div className="flex gap-2"><input className="input" readOnly value={outputDir} /><button className="btn" disabled={running} onClick={() => run(async () => { const d = await api.pickFolder(); if (d) setOutputDir(d); })}>Browse</button></div>
        <label className="label mt-4">File name pattern</label>
        <div className="flex items-center gap-2"><input className="input font-mono" value={pattern} maxLength={200} onChange={(e) => update({ pattern: e.target.value })} /><span className="text-sm text-slate-500">.xlsx</span></div>
        {database && <div className="mt-2 flex flex-wrap gap-1.5">{['{ROW}', ...database.headers.map(token)].map((t) => <button key={t} className="btn !px-2 !py-0.5 font-mono !text-xs" onClick={() => update({ pattern: `${pattern}_${t}` })}>{t}</button>)}</div>}
        <label className="mt-4 flex items-center gap-2 text-sm"><input type="checkbox" checked={skipInvalid} onChange={(e) => setSkip(e.target.checked)} />Skip invalid records</label>
        <div className="mt-4 flex items-center gap-3">
          <button className="btn btn-primary !px-6" disabled={!ready || running} onClick={start}><Play size={16} />Generate {count} document(s)</button>
          {!ready && <span className="text-sm text-slate-500">{!template ? 'Choose a template first.' : !database ? 'Import a database first.' : !project.mappings.length ? 'Map at least one cell first.' : 'Select at least one record.'}</span>}
          {!ready && <button className="btn" onClick={() => go(!template ? 'Excel Template Manager' : !project.mappings.length ? 'Smart Cell Mapping' : 'Data Import')}>Take me there</button>}
        </div>
      </Card>
      {progress && (
        <Card title={<span className="flex items-center gap-2">Progress <Badge tone={statusTone(progress.status)}>{progress.status}</Badge></span>} actions={running ? (
          <>
            {progress.status === 'paused'
              ? <button className="btn" onClick={() => run(async () => { await api.control('resume'); setProgress({ ...progress, status: 'running' }); })}><Play size={14} />Resume</button>
              : <button className="btn" onClick={() => run(async () => { await api.control('pause'); setProgress({ ...progress, status: 'paused' }); })}><Pause size={14} />Pause</button>}
            <button className="btn" onClick={() => run(() => api.control('cancel'))}><Square size={14} />Cancel</button>
          </>) : progress.id && <button className="btn" onClick={() => run(() => api.openOutput(progress.id))}><FolderOpen size={14} />Open folder</button>}>
          <div className="mb-3 h-3 overflow-hidden rounded-full bg-slate-100"><div className="h-full rounded-full bg-gradient-to-r from-emerald-500 to-emerald-400 transition-all" style={{ width: `${(done / progress.total) * 100}%` }} /></div>
          <div className="mb-3 grid grid-cols-4 gap-3"><Stat label="Processed" value={`${done} / ${progress.total}`} /><Stat label="Generated" value={progress.success} tone="green" /><Stat label="Skipped" value={progress.skipped} tone="amber" /><Stat label="Failed" value={progress.failed} tone="red" /></div>
          {progress.error && <p className="mb-3 rounded-lg bg-rose-50 p-3 text-sm text-rose-700 select-text">{progress.error}</p>}
          <Results rows={recent} />
          {progress.total > 200 && <p className="mt-2 text-xs text-slate-500">Showing the latest 200. The full list is in Processing History.</p>}
        </Card>
      )}
    </>
  );
}

function useRun(id) {
  const { run } = useApp();
  const [detail, setDetail] = useState(null);
  useEffect(() => { setDetail(null); if (id) run(async () => setDetail(await api.runDetail(id))); }, [id]); // eslint-disable-line
  return detail;
}

export function Files() {
  const { store, run, go } = useApp();
  const [id, setId] = useState(store.history[0]?.id || '');
  const [search, setSearch] = useState('');
  const detail = useRun(id);
  if (!store.history.length) return <Empty>Generated files appear here after your first batch.</Empty>;
  const files = (detail?.results || []).filter((r) => r.status === 'success' && `${r.file} ${r.name}`.toLowerCase().includes(search.toLowerCase()));
  return (
    <Card>
      <div className="mb-3 flex gap-2">
        <select className="input !w-96" value={id} onChange={(e) => setId(e.target.value)}>{store.history.map((r) => <option key={r.id} value={r.id}>{r.project} · {new Date(r.date).toLocaleString('en-GB')} · {r.success} files</option>)}</select>
        <input className="input" placeholder="Search by name" value={search} onChange={(e) => setSearch(e.target.value)} />
        <button className="btn whitespace-nowrap" onClick={() => run(() => api.openOutput(id))}><FolderOpen size={14} />Open folder</button>
        <button className="btn btn-primary whitespace-nowrap" onClick={() => go('Print Documents')}>Print…</button>
      </div>
      <div className="grid grid-cols-3 gap-2">{files.slice(0, 300).map((f) => <button key={f.file} className="btn !justify-start" onClick={() => run(() => api.openOutput(id, f.file))}><FileSpreadsheet size={16} className="shrink-0 text-emerald-600" /><span className="truncate">{f.file}</span></button>)}</div>
      {files.length > 300 && <p className="mt-2 text-xs text-slate-500">{files.length} files. Showing 300; search to narrow the list.</p>}
    </Card>
  );
}

export function HistoryPage() {
  const { store, run, notify } = useApp();
  const [id, setId] = useState('');
  const [status, setStatus] = useState('');
  const detail = useRun(id);
  if (!store.history.length) return <Empty>No batch has been run yet.</Empty>;
  return (
    <>
      <Card>
        <div className="max-h-72 overflow-auto"><table className="data"><thead><tr><th>Date</th><th>Project</th><th>Template</th><th>Database</th><th>Status</th><th>Generated</th><th>Skipped</th><th>Failed</th><th /></tr></thead><tbody>
          {store.history.map((r) => <tr key={r.id}><td>{new Date(r.date).toLocaleString('en-GB')}</td><td>{r.project}</td><td>{r.template}</td><td>{r.database}</td><td><Badge tone={statusTone(r.status)}>{r.status}</Badge></td><td>{r.success}/{r.total}</td><td>{r.skipped}</td><td>{r.failed}</td><td><button className="btn !py-1" onClick={() => setId(r.id)}>Details</button></td></tr>)}
        </tbody></table></div>
      </Card>
      {detail && (
        <Card title={`${detail.project} · ${detail.results.length} record(s) processed`} actions={<>
          <select className="input !w-40" value={status} onChange={(e) => setStatus(e.target.value)}><option value="">All results</option><option>success</option><option>skipped</option><option>failed</option></select>
          <button className="btn whitespace-nowrap" onClick={() => run(async () => { if (await api.exportReport(detail.id)) notify('Report exported.'); })}><Download size={14} />Export CSV</button></>}>
          {detail.error && <p className="mb-2 text-sm text-rose-600">{detail.error}</p>}
          <Results rows={detail.results.filter((r) => !status || r.status === status).slice(0, 500)} onOpen={(f) => run(() => api.openOutput(detail.id, f))} />
        </Card>
      )}
    </>
  );
}

export function SettingsPage() {
  const { store, run, refresh, notify } = useApp();
  const [s, setS] = useState(store.settings);
  return (
    <Card title="Defaults" className="max-w-2xl">
      <label className="label">Default output folder</label>
      <div className="flex gap-2"><input className="input" readOnly value={s.outputDir} /><button className="btn" onClick={() => run(async () => { const d = await api.pickFolder(); if (d) setS({ ...s, outputDir: d }); })}>Browse</button></div>
      <label className="label mt-4">Default file name pattern</label><input className="input font-mono" value={s.pattern} onChange={(e) => setS({ ...s, pattern: e.target.value })} />
      <label className="label mt-4">Date order in your data</label>
      <select className="input" value={s.dateOrder} onChange={(e) => setS({ ...s, dateOrder: e.target.value })}><option value="DMY">Day / Month / Year</option><option value="MDY">Month / Day / Year</option><option value="YMD">Year - Month - Day</option></select>
      <label className="mt-4 flex items-center gap-2 text-sm"><input type="checkbox" checked={s.skipInvalid} onChange={(e) => setS({ ...s, skipInvalid: e.target.checked })} />Skip invalid records by default</label>
      <button className="btn btn-primary mt-5" onClick={() => run(async () => { await api.saveSettings(s); await refresh(); notify('Settings saved.'); })}>Save settings</button>
    </Card>
  );
}

const HELP = [
  ['How do I print?', 'Open Print Documents, pick a batch, tick the files, choose the printer and copies. Printing uses Microsoft Excel, so it must be installed. The template’s page setup and print area are applied.'],
  ['How do I start?', 'Import a template, import your database, click cells and assign columns, check the preview, then generate. No placeholders are needed in the template.'],
  ['Why is a cell refused?', 'Inside a merged area only the top-left cell can receive a value. Table headers, array formulas and the source cell of a shared formula are protected so the workbook stays valid.'],
  ['My template is .xls', 'Open it in Excel, choose Save As > Excel Workbook (.xlsx) and import that file. Direct XLS conversion loses formatting.'],
  ['Dates or leading zeros look wrong', 'Check the date order in Settings. To keep leading zeros, set the field to “Text”.'],
  ['Are my files sent anywhere?', 'No. The application blocks all network requests.'],
  ['Where are my templates and history?', 'In the ExcelFlow Pro folder of your Windows user profile (%APPDATA%). History includes the names of the people processed.'],
];
export const Help = () => <div className="grid max-w-3xl gap-3">{HELP.map(([q, a]) => <Card key={q} title={q}><p className="text-sm text-slate-600 select-text">{a}</p></Card>)}</div>;
~~~~

## src/pages/setup.jsx

~~~~jsx
import { useEffect, useState } from 'react';
import { AlertTriangle, ArrowRight, Trash2 } from 'lucide-react';
import { api, useApp, Card, Badge, Stat, Empty, DropZone, statusTone } from '../ui.jsx';
import Grid, { SheetTabs } from '../components/Grid.jsx';

export function Dashboard() {
  const { store, go, openProject, run, refresh, database } = useApp();
  const made = store.history.reduce((n, r) => n + r.success, 0);
  const steps = [['1. Import a template', 'Excel Template Manager'], ['2. Import your database', 'Data Import'], ['3. Map cells', 'Smart Cell Mapping'], ['4. Generate documents', 'Generate Documents']];
  return (
    <>
      <div className="rounded-2xl bg-gradient-to-r from-blue-600 to-violet-600 p-6 text-white">
        <h2 className="text-xl font-bold">One template. One database. One file per person.</h2>
        <p className="mt-1 text-sm text-blue-100">Everything runs on this computer. No file is ever uploaded.</p>
        <div className="mt-4 flex flex-wrap gap-2">{steps.map(([label, to]) => <button key={to} className="btn !border-white/30 !bg-white/15 !text-white" onClick={() => go(to)}>{label}<ArrowRight size={14} /></button>)}</div>
      </div>
      <div className="grid grid-cols-4 gap-4">
        <Stat label="Saved templates" value={store.templates.length} /><Stat label="Saved projects" value={store.projects.length} />
        <Stat label="Documents generated" value={made} tone="green" /><Stat label="Records loaded" value={database?.total ?? 0} />
      </div>
      <div className="grid grid-cols-2 gap-5">
        <Card title="Projects">
          {!store.projects.length && <p className="text-sm text-slate-500">No saved project yet.</p>}
          {store.projects.slice(0, 8).map((p) => (
            <div key={p.id} className="flex items-center justify-between border-t border-slate-100 py-2 text-sm">
              <div><div className="font-medium">{p.name}</div><div className="text-xs text-slate-500">{p.mappings.length} mapped field(s) · {new Date(p.updated).toLocaleDateString('en-GB')}</div></div>
              <div className="flex gap-2"><button className="btn !py-1" onClick={() => openProject(p.id)}>Open</button>
                <button aria-label="Delete project" className="btn !py-1" onClick={() => confirm(`Delete project "${p.name}"?`) && run(async () => { await api.deleteProject(p.id); await refresh(); })}><Trash2 size={14} /></button></div>
            </div>
          ))}
        </Card>
        <Card title="Recent batches">
          {!store.history.length && <p className="text-sm text-slate-500">Nothing generated yet.</p>}
          {store.history.slice(0, 8).map((r) => (
            <div key={r.id} className="flex items-center justify-between border-t border-slate-100 py-2 text-sm">
              <div><div className="font-medium">{r.project}</div><div className="text-xs text-slate-500">{new Date(r.date).toLocaleString('en-GB')}</div></div>
              <div className="flex items-center gap-2"><span>{r.success}/{r.total}</span><Badge tone={statusTone(r.status)}>{r.status}</Badge></div>
            </div>
          ))}
        </Card>
      </div>
    </>
  );
}

export function NewProject() {
  const { store, newProject, run, useTemplate, project, template, database, go, notify } = useApp();
  const [name, setName] = useState('');
  return (
    <div className="grid max-w-3xl gap-5">
      <Card title="Create a project">
        <label className="label">Project name</label>
        <div className="flex gap-2"><input className="input" value={name} maxLength={120} onChange={(e) => setName(e.target.value)} placeholder="Employee forms 2027" />
          <button className="btn btn-primary whitespace-nowrap" onClick={async () => { await newProject(name.trim()); notify('New project started.'); }}>Start new project</button></div>
      </Card>
      <Card title={`Set up "${project.name}"`}>
        <label className="label">Excel template</label>
        <div className="flex gap-2">
          <select className="input" value={template?.id || ''} onChange={(e) => e.target.value && run(async () => useTemplate(await api.openTemplate(e.target.value)))}>
            <option value="">Choose a saved template…</option>{store.templates.map((t) => <option key={t.id} value={t.id}>{t.name}</option>)}
          </select>
          <button className="btn whitespace-nowrap" onClick={() => go('Excel Template Manager')}>Import new</button>
        </div>
        <label className="label mt-4">Database</label>
        <div className="flex items-center justify-between text-sm"><span>{database ? `${database.name} · ${database.total} records` : 'Not imported yet'}</span><button className="btn" onClick={() => go('Data Import')}>{database ? 'Change' : 'Import'}</button></div>
        <button className="btn btn-primary mt-5" disabled={!template || !database} onClick={() => go('Smart Cell Mapping')}>Continue to mapping<ArrowRight size={15} /></button>
      </Card>
    </div>
  );
}

export function Templates() {
  const { store, run, refresh, template, useTemplate, setTemplate, notify, go } = useApp();
  const [active, setActive] = useState('');
  const [cell, setCell] = useState('');
  const sheet = template?.preview.find((s) => s.name === active) || template?.preview[0];
  const added = async (t) => { if (!t) return; useTemplate(t); await refresh(); notify('Template saved.'); };
  const c = sheet?.cells[cell];
  return (
    <>
      <div className="grid grid-cols-2 gap-5">
        <DropZone title="Drop an Excel template here" hint="XLSX (recommended) or XLS" onBrowse={() => run(async () => added(await api.pickTemplate()))} onDrop={(f) => run(async () => added(await api.dropTemplate(f)))} />
        <Card title="Saved templates" className="max-h-52 overflow-auto">
          {!store.templates.length && <p className="text-sm text-slate-500">Imported templates are copied here. Your original file is never modified.</p>}
          {store.templates.map((t) => (
            <div key={t.id} className="flex items-center justify-between border-t border-slate-100 py-1.5 text-sm">
              <span className="truncate">{t.name} {template?.id === t.id && <Badge tone="green">in use</Badge>}</span>
              <div className="flex gap-2"><button className="btn !py-1" onClick={() => run(async () => useTemplate(await api.openTemplate(t.id)))}>Use</button>
                <button aria-label="Delete template" className="btn !py-1" onClick={() => confirm(`Remove "${t.name}" from saved templates?`) && run(async () => { await api.deleteTemplate(t.id); if (template?.id === t.id) setTemplate(null); await refresh(); })}><Trash2 size={14} /></button></div>
            </div>
          ))}
        </Card>
      </div>
      {template && sheet && (
        <Card title={template.name} className="flex min-h-[460px] flex-1 flex-col" actions={<button className="btn btn-primary" onClick={() => go('Smart Cell Mapping')}>Map cells<ArrowRight size={15} /></button>}>
          {(template.converted ? ['Converted from XLS: the original formatting was not preserved.', ...template.warnings] : template.warnings).map((w) => <div key={w} className="mb-2 flex gap-2 rounded-lg bg-amber-50 p-2 text-sm text-amber-800"><AlertTriangle size={16} />{w}</div>)}
          <div className="mb-2 flex items-center justify-between gap-3">
            <SheetTabs sheets={template.preview} active={sheet.name} onChange={(n) => { setActive(n); setCell(''); }} />
            <div className="truncate text-xs text-slate-500">{cell ? [cell, c?.f ? `Formula: =${c.f}` : `Content: ${c?.t || '(empty)'}`, c?.font && `Font: ${c.font}`, c?.nf && `Format: ${c.nf}`].filter(Boolean).join(' · ') : 'Click a cell to inspect it'}</div>
          </div>
          <Grid sheet={sheet} selected={cell} onSelect={setCell} />
        </Card>
      )}
    </>
  );
}

export function DataImport() {
  const { database, useDatabase, run, rules, project, update, selection, setSelection, notify } = useApp();
  const [query, setQuery] = useState({ search: '', filter: 'all', sort: '', desc: false, page: 0 });
  const [data, setData] = useState(null);
  const [columns, setColumns] = useState(false);
  const rulesKey = JSON.stringify(rules);
  useEffect(() => {
    if (!database) { setData(null); return undefined; }
    const t = setTimeout(() => run(async () => setData(await api.records({ ...query, rules }))), 200);
    return () => clearTimeout(t);
  }, [database?.path, database?.sheet, query, rulesKey]); // eslint-disable-line
  const load = (fn) => run(async () => { const d = await fn(); if (d) { useDatabase(d); setQuery((q) => ({ ...q, page: 0, sort: '', search: '' })); notify(`${d.total} records imported.`); } });
  const hidden = new Set(project.hiddenColumns || []);
  const picked = selection === null ? null : new Set(selection);
  const toggle = (i) => { const next = new Set(picked ?? [...Array(database.total).keys()]); next.has(i) ? next.delete(i) : next.add(i); setSelection([...next].sort((a, b) => a - b)); };
  const selectMatches = () => run(async () => setSelection((await api.records({ ...query, rules, withIds: true })).ids));
  return (
    <>
      <DropZone title={database ? `${database.name} · drop another file to replace it` : 'Drop your database here'} hint="XLSX, XLS or CSV. Headers are detected automatically." onBrowse={() => load(api.pickDatabase)} onDrop={(f) => load(() => api.dropDatabase(f))} />
      {database && data && (
        <>
          <div className="grid grid-cols-5 gap-4">
            {[['Total records', 'total', 'slate', 'all'], ['Valid records', 'valid', 'green'], ['Invalid records', 'invalid', 'red', 'invalid'], ['Duplicate records', 'duplicates', 'amber', 'duplicate'], ['Missing information', 'incomplete', 'amber', 'missing']].map(([label, key, tone, filter]) => (
              <Stat key={key} label={label} value={data.stats[key]} tone={tone} active={filter && query.filter === filter && filter !== 'all'} onClick={filter && (() => setQuery({ ...query, filter, page: 0 }))} />
            ))}
          </div>
          <Card>
            <div className="mb-3 flex flex-wrap items-end gap-3">
              <div className="w-64"><label className="label">Search</label><input className="input" value={query.search} onChange={(e) => setQuery({ ...query, search: e.target.value, page: 0 })} placeholder="Any value" /></div>
              {database.sheets.length > 1 && <div><label className="label">Sheet</label><select className="input" value={database.sheet} onChange={(e) => load(() => api.databaseSheet(e.target.value))}>{database.sheets.map((s) => <option key={s}>{s}</option>)}</select></div>}
              <div><label className="label">Duplicates are detected by</label><select className="input" value={project.keyColumn} onChange={(e) => update({ keyColumn: e.target.value })}><option value="">Entire row</option>{database.headers.map((h) => <option key={h}>{h}</option>)}</select></div>
              <button className="btn" onClick={() => setColumns(!columns)}>Columns and validation</button>
              <button className="btn" onClick={selectMatches}>Select these {data.matched}</button>
              <button className="btn" disabled={selection === null} onClick={() => setSelection(null)}>Select all</button>
              <span className="pb-2 text-sm font-semibold text-violet-700">{selection === null ? database.total : selection.length} selected</span>
            </div>
            {columns && (
              <div className="mb-3 max-h-52 overflow-auto rounded-xl bg-slate-50 p-3">
                <table className="data"><thead><tr><th>Column</th><th>Empty values</th><th>Show</th><th>Required</th></tr></thead><tbody>
                  {database.headers.map((h, i) => (
                    <tr key={h}><td>{h}</td><td>{data.stats.missingByColumn[i]}</td>
                      <td><input type="checkbox" checked={!hidden.has(h)} onChange={() => update({ hiddenColumns: hidden.has(h) ? [...hidden].filter((x) => x !== h) : [...hidden, h] })} /></td>
                      <td><input type="checkbox" checked={project.requiredColumns.includes(h)} onChange={(e) => update({ requiredColumns: e.target.checked ? [...project.requiredColumns, h] : project.requiredColumns.filter((x) => x !== h) })} /></td></tr>
                  ))}
                </tbody></table>
              </div>
            )}
            <div className="max-h-[420px] overflow-auto rounded-xl border border-slate-200">
              <table className="data">
                <thead><tr><th /><th>#</th><th>Status</th>{database.headers.map((h) => !hidden.has(h) && <th key={h} className="cursor-pointer" onClick={() => setQuery({ ...query, sort: h, desc: query.sort === h && !query.desc })}>{h}{query.sort === h ? (query.desc ? ' ▼' : ' ▲') : ''}</th>)}</tr></thead>
                <tbody>{data.rows.map((r) => (
                  <tr key={r.index}>
                    <td><input type="checkbox" aria-label={`Select record ${r.index + 1}`} checked={!picked || picked.has(r.index)} onChange={() => toggle(r.index)} /></td><td>{r.index + 1}</td>
                    <td title={r.problems.join('\n')}>{r.problems.length ? <Badge tone="red">Invalid</Badge> : r.duplicateOf !== undefined ? <Badge tone="amber">Duplicate of #{r.duplicateOf + 1}</Badge> : <Badge tone="green">Valid</Badge>}</td>
                    {r.cells.map((c, i) => !hidden.has(database.headers[i]) && <td key={i} title={c}>{c || <span className="text-slate-300">empty</span>}</td>)}
                  </tr>
                ))}</tbody>
              </table>
            </div>
            <div className="mt-3 flex items-center justify-end gap-3 text-sm">
              <button className="btn !py-1" disabled={!data.page} onClick={() => setQuery({ ...query, page: data.page - 1 })}>Previous</button>
              Page {data.page + 1} of {Math.max(1, Math.ceil(data.matched / 50))}
              <button className="btn !py-1" disabled={(data.page + 1) * 50 >= data.matched} onClick={() => setQuery({ ...query, page: data.page + 1 })}>Next</button>
            </div>
          </Card>
        </>
      )}
      {!database && <Empty>Your records and statistics appear here after import.</Empty>}
    </>
  );
}
~~~~

## src/styles.css

~~~~css
@import "tailwindcss";
@layer base {
  html, body, #root { height: 100%; }
  body { font-family: "Segoe UI Variable", "Segoe UI", system-ui, sans-serif; color: #0f172a; background: #f6f7fb; user-select: none; }
}
@layer components {
  .card { @apply rounded-2xl border border-slate-200 bg-white p-5 shadow-sm; }
  .btn { @apply inline-flex cursor-pointer items-center justify-center gap-2 rounded-lg border border-slate-200 bg-white px-3.5 py-2 text-sm font-medium text-slate-700 transition hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-45; }
  .btn-primary { @apply border-transparent bg-gradient-to-r from-blue-600 to-violet-600 text-white hover:brightness-110; }
  .input { @apply w-full rounded-lg border border-slate-200 bg-white px-3 py-2 text-sm outline-none select-text focus:border-violet-500 focus:ring-2 focus:ring-violet-200; }
  .label { @apply mb-1 block text-xs font-semibold text-slate-500; }
  table.data { @apply w-full border-collapse text-sm; }
  table.data th { @apply sticky top-0 bg-slate-50 px-3 py-2 text-left text-xs font-semibold whitespace-nowrap text-slate-500; }
  table.data td { @apply max-w-64 truncate border-t border-slate-100 px-3 py-2 whitespace-nowrap; }
  .page { animation: rise .25s ease-out; }
}
@keyframes rise { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }
~~~~

## src/ui.jsx

~~~~jsx
import { createContext, useContext, useState } from 'react';
import { UploadCloud } from 'lucide-react';

export const api = window.excelflow;
export const Ctx = createContext(null);
export const useApp = () => useContext(Ctx);

export const Card = ({ title, actions, className = '', children }) => (
  <section className={`card ${className}`}>
    {(title || actions) && <div className="mb-3 flex items-center justify-between gap-3"><h2 className="font-semibold">{title}</h2><div className="flex gap-2">{actions}</div></div>}
    {children}
  </section>
);
const TONES = { slate: 'bg-slate-100 text-slate-600', green: 'bg-emerald-100 text-emerald-700', red: 'bg-rose-100 text-rose-700', amber: 'bg-amber-100 text-amber-800', violet: 'bg-violet-100 text-violet-700' };
export const Badge = ({ tone = 'slate', children }) => <span className={`inline-block rounded-full px-2 py-0.5 text-xs font-semibold ${TONES[tone]}`}>{children}</span>;
export const statusTone = (s) => ({ success: 'green', completed: 'green', printing: 'violet', failed: 'red', skipped: 'amber', cancelled: 'amber', paused: 'amber', running: 'violet' })[s] || 'slate';
export const Stat = ({ label, value, tone = 'slate', onClick, active }) => (
  <button type="button" onClick={onClick} className={`card !p-4 text-left ${onClick ? 'cursor-pointer hover:border-violet-300' : 'cursor-default'} ${active ? '!border-violet-500 ring-2 ring-violet-200' : ''}`}>
    <div className="text-xs font-semibold text-slate-500">{label}</div>
    <div className={`mt-1 text-2xl font-bold ${tone === 'green' ? 'text-emerald-600' : tone === 'red' ? 'text-rose-600' : tone === 'amber' ? 'text-amber-600' : ''}`}>{value}</div>
  </button>
);
export const Empty = ({ children, action }) => <div className="card flex flex-col items-center gap-3 !py-14 text-center text-slate-500">{children}{action}</div>;
export function DropZone({ onBrowse, onDrop, title, hint }) {
  const [over, setOver] = useState(false);
  return (
    <div onDragOver={(e) => { e.preventDefault(); setOver(true); }} onDragLeave={() => setOver(false)}
      onDrop={(e) => { e.preventDefault(); setOver(false); const f = e.dataTransfer.files[0]; if (f) onDrop(f); }}
      className={`flex flex-col items-center gap-2 rounded-2xl border-2 border-dashed p-7 text-center transition ${over ? 'border-violet-500 bg-violet-50' : 'border-slate-300 bg-white'}`}>
      <UploadCloud className="text-violet-600" size={34} />
      <div className="font-semibold">{title}</div>
      <div className="text-sm text-slate-500">{hint}</div>
      <button className="btn btn-primary mt-1" onClick={onBrowse}>Browse files</button>
    </div>
  );
}
~~~~

## test/engine.test.js

~~~~js
'use strict';
const test = require('node:test');
const assert = require('node:assert');
const fs = require('fs');
const os = require('os');
const path = require('path');
const { execFileSync } = require('child_process');
const JSZip = require('jszip');
const { loadDatabase } = require('../electron/lib/database');
const { generateBatch, validateMappings } = require('../electron/lib/generate');
const { previewTemplate, loadForReading } = require('../electron/lib/preview');
const { suggest } = require('../electron/lib/suggest');
const { analyze, sanitize } = require('../electron/lib/records');

const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'efp-'));
execFileSync(process.env.PYTHON || 'python', [path.join(__dirname, 'make_fixtures.py'), dir]);
const templatePath = path.join(dir, 'template.xlsx');
const master = fs.readFileSync(templatePath);
const map = (cell, column, type = 'auto', sheet = 'Employee Form', required = false) => ({ sheet, cell, column, type, required });
const mappings = [map('B2', 'Full Name', 'auto', 'Employee Form', true), map('B3', 'ID Number'), map('B4', 'Date of Birth'), map('B5', 'Address'), map('B6', 'Salary'), map('B3', 'Full Name', 'auto', 'Summary')];
const control = { cancelled: false, wait: async () => {} };
async function run(db, out, extra = {}) {
  const results = [];
  const status = await generateBatch({ templatePath, outputDir: out, headers: db.headers, rows: db.rows, indices: db.rows.map((_, i) => i), mappings, pattern: '{FULL_NAME}_{ID_NUMBER}', skipInvalid: true, requiredColumns: [], dateOrder: 'DMY', ...extra }, control, (r) => results.push(r));
  return { status, results };
}

test('suggests the cell next to each label', async () => {
  const s = suggest(await previewTemplate(master), ['Full Name', 'ID Number', 'Date of Birth', 'Address', 'Salary']);
  assert.deepStrictEqual(Object.fromEntries(s.filter((x) => x.sheet === 'Employee Form').map((x) => [x.column, x.cell])), { 'Full Name': 'B2', 'ID Number': 'B3', 'Date of Birth': 'B4', Address: 'B5', Salary: 'B6' });
});

test('statistics count invalid and duplicate records', () => {
  const db = loadDatabase(path.join(dir, 'people.csv'));
  const { stats } = analyze(db.headers, db.rows, { mappings: [{ ...mappings[0] }] });
  assert.strictEqual(stats.total, 5);
  assert.strictEqual(stats.invalid, 1);
  assert.strictEqual(stats.duplicates, 1);
});

test('generates independent files and preserves the template', async () => {
  const out = path.join(dir, 'out');
  const { results } = await run(loadDatabase(path.join(dir, 'people.csv')), out);
  assert.deepStrictEqual(results.map((r) => r.status), ['success', 'success', 'success', 'success', 'skipped']);
  assert.deepStrictEqual(results.slice(0, 4).map((r) => r.file), ['Ahmed_Benali_00123.xlsx', 'Sara_Alami_AB4567.xlsx', 'Mohamed_Fassi_CD8910.xlsx', 'Sara_Alami_AB4567_2.xlsx']);
  assert.ok(master.equals(fs.readFileSync(templatePath)), 'master untouched');

  const file = fs.readFileSync(path.join(out, 'Sara_Alami_AB4567.xlsx'));
  const [a, b] = await Promise.all([JSZip.loadAsync(master), JSZip.loadAsync(file)]);
  assert.deepStrictEqual(Object.keys(b.files).sort(), Object.keys(a.files).sort());
  for (const name of Object.keys(a.files)) {
    if (/xl\/worksheets\/sheet\d\.xml$|xl\/workbook\.xml$/.test(name) || a.files[name].dir) continue;
    assert.ok((await a.file(name).async('nodebuffer')).equals(await b.file(name).async('nodebuffer')), `${name} must be byte-identical`);
  }
  const wb = await loadForReading(file);
  const ws = wb.getWorksheet('Employee Form');
  assert.strictEqual(ws.getCell('B2').value, 'Sara Alami');
  assert.strictEqual(ws.getCell('B4').value.toISOString().slice(0, 10), '1985-11-02');
  assert.strictEqual(ws.getCell('B5').value, 'Quartier <Océan> & Co\nRabat');
  assert.strictEqual(ws.getCell('B6').value, 12500.5);
  assert.strictEqual(ws.getCell('B6').font.italic, true);
  assert.strictEqual(ws.getCell('B8').formula, 'B6*12');
  assert.strictEqual(wb.getWorksheet('Summary').getCell('B3').value, 'Sara Alami');

  const read = async (f) => { const w = await loadForReading(fs.readFileSync(path.join(out, f))); return w.worksheets[0]; };
  assert.strictEqual((await read('Ahmed_Benali_00123.xlsx')).getCell('B3').value, '00123');
  assert.strictEqual((await read('Mohamed_Fassi_CD8910.xlsx')).getCell('B5').value, '=1+1', 'text is never turned into a formula');
});

test('never overwrites existing files', async () => {
  const { results } = await run(loadDatabase(path.join(dir, 'people.csv')), path.join(dir, 'out'));
  assert.strictEqual(results[0].file, 'Ahmed_Benali_00123_2.xlsx');
});

test('rejects conflicting and unsafe targets', async () => {
  assert.match((await validateMappings(master, [map('B2', 'a'), map('B2', 'b')])).join(), /more than once/);
  assert.match((await validateMappings(master, [map('C2', 'a')])).join(), /merged area; use B2/);
  assert.match((await validateMappings(master, [map('A1', 'a', 'auto', 'Nope')])).join(), /not in the template/);
});

test('Windows-safe file names', () => {
  assert.strictEqual(sanitize('CON'), '_CON');
  assert.strictEqual(sanitize('..\\..\\a:b?'), 'a_b');
});

test('1,000 records', async () => {
  const db = loadDatabase(path.join(dir, 'big.xlsx'));
  const t = Date.now();
  const { status, results } = await run(db, path.join(dir, 'big'));
  console.log(`1000 files in ${((Date.now() - t) / 1000).toFixed(1)}s, rss ${Math.round(process.memoryUsage().rss / 1e6)} MB`);
  assert.strictEqual(status, 'completed');
  assert.strictEqual(results.filter((r) => r.status === 'success').length, 1000);
});

test('cancel stops the batch', async () => {
  const c = { cancelled: false, wait: async () => {} };
  const db = loadDatabase(path.join(dir, 'big.xlsx'));
  let n = 0;
  const status = await generateBatch({ templatePath, outputDir: path.join(dir, 'c'), headers: db.headers, rows: db.rows, indices: [0, 1, 2, 3], mappings, pattern: '{ROW}', requiredColumns: [], dateOrder: 'DMY' }, c, () => { if (++n === 2) c.cancelled = true; });
  assert.strictEqual(status, 'cancelled');
  assert.strictEqual(n, 2);
});

test('generated file opens in openpyxl and LibreOffice', () => {
  const f = path.join(dir, 'out', 'Sara_Alami_AB4567.xlsx');
  execFileSync(process.env.PYTHON || 'python', ['-c', 'import openpyxl,sys; w=openpyxl.load_workbook(sys.argv[1]); assert w["Employee Form"]["B2"].value=="Sara Alami"; assert len(w["Summary"]._charts)==1', f]);
});
~~~~

## test/make_fixtures.py

~~~~python
import openpyxl, csv, datetime, sys, os
from openpyxl.styles import Font, PatternFill, Border, Side, Alignment
from openpyxl.worksheet.datavalidation import DataValidation
from openpyxl.formatting.rule import CellIsRule
from openpyxl.chart import BarChart, Reference
from openpyxl.drawing.image import Image
from PIL import Image as P
out = sys.argv[1]; os.makedirs(out, exist_ok=True)
wb = openpyxl.Workbook(); ws = wb.active; ws.title = 'Employee Form'
thin = Side(style='thin', color='64748B'); box = Border(left=thin, right=thin, top=thin, bottom=thin)
ws.merge_cells('A1:D1'); ws['A1'] = 'EMPLOYEE REGISTRATION FORM'
ws['A1'].font = Font(name='Calibri', size=18, bold=True, color='FFFFFF'); ws['A1'].fill = PatternFill('solid', fgColor='1E3A8A'); ws['A1'].alignment = Alignment(horizontal='center', vertical='center'); ws.row_dimensions[1].height = 34
for i, label in enumerate(['Full Name', 'Identification Number', 'Date of Birth', 'Address', 'Salary'], 2):
    ws.cell(i, 1, label).font = Font(bold=True); ws.cell(i, 1).fill = PatternFill('solid', fgColor='E0E7FF'); ws.cell(i, 1).border = box
    ws.cell(i, 2).border = box; ws.merge_cells(start_row=i, start_column=2, end_row=i, end_column=4); ws.row_dimensions[i].height = 22
ws['B4'].number_format = 'dd/mm/yyyy'; ws['B4'].alignment = Alignment(horizontal='left'); ws['B5'].alignment = Alignment(wrap_text=True, vertical='top'); ws['B6'].number_format = '#,##0.00'; ws['B6'].font = Font(color='047857', italic=True)
ws['A8'] = 'Annual salary'; ws['B8'] = '=B6*12'; ws['B8'].number_format = '#,##0.00'
for c, w in zip('ABCD', [26, 18, 14, 14]): ws.column_dimensions[c].width = w
ws.column_dimensions['F'].hidden = True; ws.row_dimensions[12].hidden = True
dv = DataValidation(type='list', formula1='"Yes,No"'); ws.add_data_validation(dv); dv.add('B10')
ws.conditional_formatting.add('B6', CellIsRule(operator='greaterThan', formula=['10000'], fill=PatternFill('solid', fgColor='FEF3C7')))
ws.print_area = 'A1:D30'; ws.page_setup.orientation = 'landscape'; ws.oddFooter.center.text = 'Confidential'
P.new('RGB', (80, 30), (99, 102, 241)).save(out + '/logo.png'); ws.add_image(Image(out + '/logo.png'), 'A14')
s2 = wb.create_sheet('Summary'); s2.append(['Metric', 'Value']); s2.append(['Score', 5]); s2.append(['Name', None])
ch = BarChart(); ch.add_data(Reference(s2, min_col=2, min_row=1, max_row=2), titles_from_data=True); s2.add_chart(ch, 'D2')
wb.save(out + '/template.xlsx')
rows = [['Full Name', 'ID Number', 'Date of Birth', 'Address', 'Salary'],
 ['Ahmed Benali', '00123', '14/03/1990', '12 Rue Atlas, Casablanca', '8500'],
 ['Sara Alami', 'AB4567', '02/11/1985', 'Quartier <Océan> & Co\nRabat', '12500,50'],
 ['Mohamed Fassi', 'CD8910', '30/07/1978', '=1+1', '9800'],
 ['Sara Alami', 'AB4567', '02/11/1985', 'Quartier <Océan> & Co\nRabat', '12500,50'],
 ['', 'ZZ1', '31/02/2000', '', 'abc']]
with open(out + '/people.csv', 'w', newline='', encoding='utf-8') as f: csv.writer(f, delimiter=';').writerows(rows)
x = openpyxl.Workbook(); s = x.active; s.append(rows[0])
for i in range(1000): s.append([f'Person {i}', f'ID{i:05d}', datetime.datetime(1990, 1, 1) + datetime.timedelta(days=i), f'{i} Main Street', 5000 + i])
x.save(out + '/big.xlsx')
~~~~

## test/print.test.js

~~~~js
// Runs the print bridge against a stand-in for Excel (needs pwsh; skipped otherwise).
'use strict';
const test = require('node:test');
const assert = require('node:assert');
const fs = require('fs'), os = require('os'), path = require('path');
const { startPrint } = require('../electron/lib/print');
const pwsh = process.env.PWSH;

const MOCK = `
param([string]$JobFile)
function Get-CimInstance { [pscustomobject]@{ Name = 'Office' } }
function New-Object { param([switch]$ComObject, [Parameter(Position=0)]$Name)
  if ($Name -eq 'WScript.Network') { $n = [pscustomobject]@{}; $n | Add-Member ScriptMethod SetDefaultPrinter { param($p) Add-Content -LiteralPath $env:PRINT_LOG "printer $p" }; return $n }
  $books = [pscustomobject]@{}
  $books | Add-Member ScriptMethod Open { param($f) if ($f -like '*bad*') { throw 'cannot open' }
    $b = [pscustomobject]@{ File = $f }
    $b | Add-Member ScriptMethod PrintOut { param($a, $z, $copies) Add-Content -LiteralPath $env:PRINT_LOG "print $($this.File) x$copies" }
    $b | Add-Member ScriptMethod Close { }; $b }
  $x = [pscustomobject]@{ Visible = $true; DisplayAlerts = $true; AutomationSecurity = 0; Workbooks = $books }
  $x | Add-Member ScriptMethod Quit { Add-Content -LiteralPath $env:PRINT_LOG 'quit' }; $x }
`;

test('prints each file, reports failures, restores the default printer', { skip: !pwsh }, async () => {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'efpprint-'));
  process.env.PRINT_LOG = path.join(dir, 'log');
  const script = fs.readFileSync(path.join(__dirname, '../electron/lib/print.ps1'), 'utf8')
    .replace(/\[void\]\[Runtime\.InteropServices\.Marshal\]::ReleaseComObject\(\$\w+\)/g, '')
    .replace(/^param\(.*$/m, '');
  fs.writeFileSync(path.join(dir, 'run.ps1'), MOCK + script);
  const files = ['a b;$(x).xlsx', 'bad.xlsx', 'é.xlsx'].map((f) => path.join(dir, f));
  const events = [];
  await new Promise((done) => startPrint({ files, printer: 'HP', copies: 2, sheet: '' }, (e) => { events.push(e); if (e.type === 'end') done(); },
    { command: pwsh, prefix: ['-NoProfile', '-File', path.join(dir, 'run.ps1')] }));
  assert.deepStrictEqual(events.map((e) => [e.type, e.ok, e.index]), [['file', true, 0], ['file', false, 1], ['file', true, 2], ['end', undefined, undefined]]);
  assert.strictEqual(events.at(-1).error, '');
  assert.deepStrictEqual(fs.readFileSync(process.env.PRINT_LOG, 'utf8').trim().split('\n'), ['printer HP', `print ${files[0]} x2`, `print ${files[2]} x2`, 'quit', 'printer Office']);
});
~~~~

## test/ui.js

~~~~js
// End-to-end walk through the real app (file dialogs are stubbed).
const { _electron } = require('playwright-core');
const path = require('path'), fs = require('fs'), os = require('os');
const { execFileSync } = require('child_process');
(async () => {
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'efpui-'));
  execFileSync(process.env.PYTHON || 'python', [path.join(__dirname, 'make_fixtures.py'), dir]);
  const app = await _electron.launch({ executablePath: process.env.APP || require('electron'), args: [...(process.env.APP ? [] : ['.']), '--no-sandbox', `--user-data-dir=${dir}/profile`], cwd: path.join(__dirname, '..') });
  const page = await app.firstWindow();
  const errors = [];
  page.on('console', (m) => m.type() === 'error' && errors.push(m.text()));
  page.on('pageerror', (e) => errors.push(e.message));
  const stub = (file) => app.evaluate(({ dialog }, f) => { dialog.showOpenDialog = async () => ({ canceled: false, filePaths: [f] }); }, file);
  const nav = (n) => page.locator('nav').getByRole('button', { name: n }).click();
  const shot = async (n) => { await page.waitForTimeout(700); await page.screenshot({ path: `${dir}/${n}.png` }); };
  await nav('Excel Template Manager');
  await stub(`${dir}/template.xlsx`);
  await page.getByRole('button', { name: 'Browse files' }).click();
  await page.locator('td[data-ref="A2"]').waitFor(); await shot('1-template');
  await nav('Data Import');
  await stub(`${dir}/people.csv`);
  await page.getByRole('button', { name: 'Browse files' }).click();
  await page.getByText('Total records').waitFor(); await shot('2-data');
  await nav('Smart Cell Mapping');
  await page.getByRole('button', { name: 'Accept all' }).click();
  await page.locator('td[data-ref="B2"]').click();
  await page.getByRole('button', { name: 'Validate' }).click(); await shot('3-mapping');
  await nav('Template Preview'); await shot('4-preview');
  await nav('Generate Documents');
  await stub(`${dir}/output`);
  await page.getByRole('button', { name: 'Browse', exact: true }).click();
  await page.getByRole('button', { name: /^Generate \d/ }).click();
  await page.getByText('completed').waitFor({ timeout: 20000 }); await shot('5-generate');
  await page.getByRole('button', { name: 'Save project' }).click();
  await nav('Processing History'); await page.getByRole('button', { name: 'Details' }).click(); await shot('6-history');
  await nav('Print Documents'); await page.getByRole('button', { name: /^Print \d/ }).waitFor(); await shot('7-print');
  await nav('Dashboard'); await shot('0-dashboard');
  await page.getByRole('button', { name: 'Open', exact: true }).click();
  await page.locator('td[data-ref="B2"]').waitFor();
  console.log('dir', dir, '\nfiles', fs.readdirSync(`${dir}/output`), '\nerrors', errors);
  console.log('node in renderer:', await page.evaluate(() => typeof require + ' ' + typeof process));
  await app.close();
})().catch((e) => { console.error(e); process.exit(1); });
~~~~
