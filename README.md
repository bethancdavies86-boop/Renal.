# Renal.#!/usr/bin/env bash
set -euo pipefail

echo "Creating src files for Rota app..."

mkdir -p src/components

cat > src/types.ts <<'TS'
export type WeekKey = string;

export type ClinicEntry = {
  clinic: string;
  staff: string;
};

export type ClinicRotaWeek = Record<string, ClinicEntry[]>; // day -> entries

export type OncallShift = {
  AM: string;
  PM: string;
};

export type OncallRotaWeek = Record<string, OncallShift>; // day -> shifts

export type RotaState = {
  clinicRota: Record<WeekKey, ClinicRotaWeek>;
  oncallRota: Record<WeekKey, OncallRotaWeek>;
};
TS

cat > src/utils.ts <<'TS'
export const staffList = [
  "Dr Chess","Dr Parker","Dr Mikhail","Dr Aithal","Dr Scale","Dr Williams",
  "Dr Marks","Dr Mallett","Dr Rees","Dr Gamble","Dr Shrivastava",
  "Dr Natarajan","Dr Husein",
  "Not Covered"
];

export const clinicNames = [
  "CKD Clinic",
  "PD Clinic",
  "TX Clinic",
  "NPT Clinic",
  "Bridgend Clinic",
  "Withybush Clinic",
  "GGH Clinic",
  "PPH Clinic"
];

export const getColour = (name?: string) => {
  if (!name) return "bg-white";
  if (name === "Not Covered") return "bg-red-400";
  const colours = ["bg-red-100","bg-blue-100","bg-green-100","bg-yellow-100","bg-purple-100","bg-pink-100","bg-teal-100"];
  const idx = staffList.indexOf(name || "");
  return colours[(idx >= 0 ? idx : 0) % colours.length];
};

export const getWeekOptions = () => {
  const weeks: { label: string; value: string }[] = [];
  const now = new Date();
  for (let i = -2; i <= 8; i++) {
    const d = new Date(now);
    d.setDate(now.getDate() + i * 7);
    const label = d.toLocaleDateString("en-GB");
    weeks.push({ label, value: label });
  }
  return weeks;
};

export const sanitizeFilename = (s: string) => s.replace(/[\\/:\s]+/g, "-");
TS

cat > src/components/ClinicRota.tsx <<'TSX'
import React from "react";
import { ClinicEntry } from "../types";
import { clinicNames, staffList, getColour } from "../utils";

type Props = {
  days: string[];
  data: Record<string, ClinicEntry[]>;
  onChange: (day: string, index: number, field: keyof ClinicEntry, value: string) => void;
  onAddClinic: (day: string) => void;
  onRemoveClinic: (day: string, index: number) => void;
};

export const ClinicRota: React.FC<Props> = ({ days, data, onChange, onAddClinic, onRemoveClinic }) => {
  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-semibold">Clinic Rota</h2>
      <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
        {days.map(day => (
          <div key={day} className="p-4 bg-white rounded-2xl shadow">
            <label className="block text-lg font-medium mb-2">{day}</label>
            {(data[day] || []).map((entry, index) => (
              <div key={index} className="space-y-2 mb-4">
                <select className="w-full p-2 rounded border" value={entry.clinic} onChange={e => onChange(day, index, "clinic", e.target.value)}>
                  <option value="">Select clinic</option>
                  {clinicNames.map(c => <option key={c} value={c}>{c}</option>)}
                </select>
                <select className={`w-full p-2 rounded border ${getColour(entry.staff)}`} value={entry.staff} onChange={e => onChange(day, index, "staff", e.target.value)}>
                  <option value="">Select staff</option>
                  {staffList.map(s => <option key={s} value={s}>{s}</option>)}
                </select>
                <button onClick={() => onRemoveClinic(day, index)} className="px-2 py-1 bg-red-600 text-white rounded text-sm">Remove Clinic</button>
              </div>
            ))}
            <button onClick={() => onAddClinic(day)} className="px-3 py-1 bg-blue-600 text-white rounded text-sm">+ Add Clinic</button>
          </div>
        ))}
      </div>
    </div>
  );
};

export default ClinicRota;
TSX

cat > src/components/OncallRota.tsx <<'TSX'
import React from "react";
import { OncallShift } from "../types";
import { staffList, getColour } from "../utils";

type Props = {
  days: string[];
  data: Record<string, OncallShift>;
  onChange: (day: string, shift: keyof OncallShift, val: string) => void;
};

export const OncallRota: React.FC<Props> = ({ days, data, onChange }) => {
  return (
    <div className="space-y-6">
      <h2 className="text-2xl font-semibold">On-Call Rota (AM / PM)</h2>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {days.map(day => (
          <div key={day} className="p-4 bg-white rounded-2xl shadow">
            <h3 className="text-xl font-medium mb-3">{day}</h3>
            {Object.keys(data[day] || {}).map(shift => (
              <div key={shift} className="mb-3">
                <label className="block text-sm font-semibold mb-1">{shift}</label>
                <select className={`w-full p-2 rounded border ${getColour((data[day] as any)[shift])}`} value={(data[day] as any)[shift]} onChange={e => onChange(day, shift as keyof OncallShift, e.target.value)}>
                  <option value="">Select staff</option>
                  {staffList.map(s => <option key={s} value={s}>{s}</option>)}
                </select>
              </div>
            ))}
          </div>
        ))}
      </div>
    </div>
  );
};

export default OncallRota;
TSX

cat > src/components/RotaApp.tsx <<'TSX'
import React, { useEffect, useState } from "react";
import { ClinicEntry, ClinicRotaWeek, OncallRotaWeek, RotaState } from "../types";
import { getWeekOptions, sanitizeFilename } from "../utils";
import ClinicRota from "./ClinicRota";
import OncallRota from "./OncallRota";

const clinicDays = ["Monday","Tuesday","Wednesday","Thursday","Friday"];
const oncallDays = ["Monday","Tuesday","Wednesday","Thursday","Friday","Saturday","Sunday"];

function makeInitialClinicWeek(): ClinicRotaWeek {
  return clinicDays.reduce((a, d) => ({ ...a, [d]: [{ clinic: "", staff: "" }] }), {});
}
function makeInitialOncallWeek(): OncallRotaWeek {
  return oncallDays.reduce((a, d) => ({ ...a, [d]: { AM: "", PM: "" } }), {});
}

export default function RotaApp(): JSX.Element {
  const weekOptions = getWeekOptions();
  const initialWeek = weekOptions[2]?.value || weekOptions[0].value;
  const [selectedWeek, setSelectedWeek] = useState<string>(initialWeek);

  // Load persisted or start fresh
  const loadSaved = (): RotaState | null => {
    try {
      const raw = localStorage.getItem("renal_rota");
      if (!raw) return null;
      return JSON.parse(raw) as RotaState;
    } catch {
      return null;
    }
  };

  const saved = loadSaved();

  const [clinicRota, setClinicRota] = useState<Record<string, ClinicRotaWeek>>(() => saved?.clinicRota ?? { [initialWeek]: makeInitialClinicWeek() });
  const [oncallRota, setOncallRota] = useState<Record<string, OncallRotaWeek>>(() => saved?.oncallRota ?? { [initialWeek]: makeInitialOncallWeek() });

  const ensureWeekStructures = (week: string) => {
    setClinicRota(prev => prev[week] ? prev : { ...prev, [week]: makeInitialClinicWeek() });
    setOncallRota(prev => prev[week] ? prev : { ...prev, [week]: makeInitialOncallWeek() });
  };

  useEffect(() => {
    ensureWeekStructures(selectedWeek);
  }, [selectedWeek]);

  useEffect(() => {
    try {
      localStorage.setItem("renal_rota", JSON.stringify({ clinicRota, oncallRota }));
    } catch {
      // ignore
    }
  }, [clinicRota, oncallRota]);

  // Undo state for reset action
  const [undoSnapshot, setUndoSnapshot] = useState<null | { clinicWeek: ClinicRotaWeek; oncallWeek: OncallRotaWeek }>(null);
  const [undoTimer, setUndoTimer] = useState<number | null>(null);

  const resetWeek = (week: string) => {
    const prevClinic = clinicRota[week];
    const prevOncall = oncallRota[week];
    setUndoSnapshot({ clinicWeek: JSON.parse(JSON.stringify(prevClinic)), oncallWeek: JSON.parse(JSON.stringify(prevOncall)) });
    setClinicRota(prev => ({ ...prev, [week]: makeInitialClinicWeek() }));
    setOncallRota(prev => ({ ...prev, [week]: makeInitialOncallWeek() }));
    if (undoTimer) window.clearTimeout(undoTimer);
    const id = window.setTimeout(() => {
      setUndoSnapshot(null);
      setUndoTimer(null);
    }, 8000);
    setUndoTimer(id);
  };

  const undoReset = () => {
    if (!undoSnapshot) return;
    setClinicRota(prev => ({ ...prev, [selectedWeek]: undoSnapshot.clinicWeek }));
    setOncallRota(prev => ({ ...prev, [selectedWeek]: undoSnapshot.oncallWeek }));
    if (undoTimer) window.clearTimeout(undoTimer);
    setUndoTimer(null);
    setUndoSnapshot(null);
  };

  const exportToExcel = async () => {
    try {
      const XLSX = await import("xlsx");
      if (!clinicRota[selectedWeek] || !oncallRota[selectedWeek]) {
        alert("No data for selected week to export.");
        return;
      }
      const clinicRows = clinicDays.map(d => {
        const row: Record<string, string> = { Day: d };
        (clinicRota[selectedWeek][d] || []).forEach((entry, i) => {
          row[\`Clinic \${i+1} Name\`] = entry.clinic;
          row[\`Clinic \${i+1} Staff\`] = entry.staff;
        });
        return row;
      });
      const clinicSheet = (XLSX.utils as any).json_to_sheet(clinicRows);
      const oncallRows = oncallDays.map(d => ({ Day: d, AM: oncallRota[selectedWeek][d]?.AM ?? "", PM: oncallRota[selectedWeek][d]?.PM ?? "" }));
      const oncallSheet = (XLSX.utils as any).json_to_sheet(oncallRows);

      const wb = (XLSX.utils as any).book_new();
      (XLSX.utils as any).book_append_sheet(wb, clinicSheet, "Clinic Rota");
      (XLSX.utils as any).book_append_sheet(wb, oncallSheet, "On-Call Rota");

      const safeWeek = sanitizeFilename(selectedWeek);
      (XLSX as any).writeFile(wb, \`Rota_\${safeWeek}.xlsx\`);
    } catch (err) {
      console.error(err);
      alert("Excel export failed — ensure xlsx is available in your build.");
    }
  };

  const exportToCSV = () => {
    if (!clinicRota[selectedWeek] || !oncallRota[selectedWeek]) {
      alert("No data for selected week to export.");
      return;
    }
    const lines: string[] = [];
    const pushRow = (cells: string[]) => {
      lines.push(cells.map(c => \`"\${(c ?? "").replace(/"/g, '""')}"\`).join(","));
    };

    lines.push(\`"Clinic Rota for \${selectedWeek}"\`);
    const maxClinics = Math.max(...clinicDays.map(d => clinicRota[selectedWeek][d]?.length ?? 0));
    const headers = ["Day"];
    for (let i = 0; i < maxClinics; i++) {
      headers.push(\`Clinic \${i+1} Name\`, \`Clinic \${i+1} Staff\`);
    }
    pushRow(headers);
    clinicDays.forEach(d => {
      const cells = [d];
      const entries = clinicRota[selectedWeek][d] || [];
      for (let i = 0; i < maxClinics; i++) {
        const e = entries[i];
        cells.push(e?.clinic ?? "", e?.staff ?? "");
      }
      pushRow(cells);
    });

    lines.push("");
    lines.push(\`"On-Call Rota for \${selectedWeek}"\`);
    pushRow(["Day", "AM", "PM"]);
    oncallDays.forEach(d => {
      const s = oncallRota[selectedWeek][d] || { AM: "", PM: "" };
      pushRow([d, s.AM, s.PM]);
    });

    const blob = new Blob([lines.join("\n")], { type: "text/csv;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = \`Rota_\${sanitizeFilename(selectedWeek)}.csv\`;
    a.click();
    URL.revokeObjectURL(url);
  };

  const printView = () => {
    if (!clinicRota[selectedWeek] || !oncallRota[selectedWeek]) {
      alert("No data for selected week to print.");
      return;
    }
    const style = \`
      <style>
        body { font-family: Arial, Helvetica, sans-serif; padding: 20px; color: #111; }
        h1 { font-size: 20px; margin-bottom: 8px; }
        table { width: 100%; border-collapse: collapse; margin-bottom: 18px; }
        th, td { border: 1px solid #ccc; padding: 6px 8px; text-align: left; font-size: 12px; }
        th { background: #f7f7f7; }
        @media print { body { -webkit-print-color-adjust: exact; } }
      </style>
    \`;
    const clinicRowsHtml = clinicDays.map(d => {
      const entries = clinicRota[selectedWeek][d] || [];
      const entryCells = entries.map(e => \`<td>\${e.clinic}</td><td>\${e.staff}</td>\`).join("");
      return \`<tr><td>\${d}</td>\${entryCells}</tr>\`;
    }).join("");
    const maxClinics = Math.max(...clinicDays.map(d => clinicRota[selectedWeek][d]?.length ?? 0));
    let clinicHeaderCols = "<th>Day</th>";
    for (let i = 0; i < maxClinics; i++) clinicHeaderCols += \`<th>Clinic \${i+1} Name</th><th>Clinic \${i+1} Staff</th>\`;
    const clinicTable = \`<h1>Clinic Rota — \${selectedWeek}</h1><table><thead><tr>\${clinicHeaderCols}</tr></thead><tbody>\${clinicRowsHtml}</tbody></table>\`;

    const oncallRowsHtml = oncallDays.map(d => {
      const s = oncallRota[selectedWeek][d] || { AM: "", PM: "" };
      return \`<tr><td>\${d}</td><td>\${s.AM}</td><td>\${s.PM}</td></tr>\`;
    }).join("");
    const oncallTable = \`<h1>On-Call Rota — \${selectedWeek}</h1><table><thead><tr><th>Day</th><th>AM</th><th>PM</th></tr></thead><tbody>\${oncallRowsHtml}</tbody></table>\`;

    const html = \`<!doctype html><html><head><meta charset="utf-8">\${style}</head><body>\${clinicTable}\${oncallTable}</body></html>\`;
    const w = window.open("", "_blank", "noopener,noreferrer");
    if (!w) {
      alert("Unable to open print window (blocked).");
      return;
    }
    w.document.open();
    w.document.write(html);
    w.document.close();
    setTimeout(() => w.print(), 250);
  };

  if (!clinicRota[selectedWeek] || !oncallRota[selectedWeek]) return null;

  return (
    <div className="p-6 space-y-6">
      <h1 className="text-3xl font-bold mb-4 flex items-center justify-between">
        Interactive Rota
        <div className="flex gap-3">
          <button onClick={exportToExcel} className="px-3 py-2 rounded-xl bg-green-600 text-white shadow">Export to Excel</button>
          <button onClick={exportToCSV} className="px-3 py-2 rounded-xl bg-yellow-600 text-white shadow">Export CSV</button>
          <button onClick={printView} className="px-3 py-2 rounded-xl bg-indigo-600 text-white shadow">Print View</button>
        </div>
      </h1>

      <div className="flex items-center gap-4">
        <div>
          <label className="block mb-2 text-lg font-semibold">Select Week</label>
          <select className="p-3 rounded-xl border" value={selectedWeek} onChange={(e) => setSelectedWeek(e.target.value)}>
            {getWeekOptions().map(w => <option key={w.value} value={w.value}>{w.label}</option>)}
          </select>
        </div>

        <div className="ml-auto flex items-center gap-2">
          <button onClick={() => resetWeek(selectedWeek)} className="px-3 py-2 bg-red-600 text-white rounded">Reset Week</button>
        </div>
      </div>

      {undoSnapshot && (
        <div className="p-3 bg-yellow-100 rounded-md flex items-center justify-between">
          <div>Week reset — <strong>undo</strong> available for a few seconds.</div>
          <div className="flex items-center gap-2">
            <button onClick={undoReset} className="px-3 py-1 bg-gray-800 text-white rounded">Undo</button>
          </div>
        </div>
      )}

      <ClinicRota
        days={clinicDays}
        data={clinicRota[selectedWeek]}
        onChange={(day, index, field, value) => {
          const updated = [...clinicRota[selectedWeek][day]];
          updated[index] = { ...updated[index], [field]: value } as ClinicEntry;
          setClinicRota(prev => ({ ...prev, [selectedWeek]: { ...prev[selectedWeek], [day]: updated } }));
        }}
        onAddClinic={day => {
          setClinicRota(prev => ({ ...prev, [selectedWeek]: { ...prev[selectedWeek], [day]: [...(prev[selectedWeek][day] || []), { clinic: "", staff: "" }] } }));
        }}
        onRemoveClinic={(day, index) => {
          const updated = [...clinicRota[selectedWeek][day]];
          updated.splice(index, 1);
          setClinicRota(prev => ({ ...prev, [selectedWeek]: { ...prev[selectedWeek], [day]: updated } }));
        }}
      />

      <OncallRota
        days={oncallDays}
        data={oncallRota[selectedWeek]}
        onChange={(day, shift, val) => {
          setOncallRota(prev => ({ ...prev, [selectedWeek]: { ...prev[selectedWeek], [day]: { ...prev[selectedWeek][day], [shift]: val } } }));
        }}
      />
    </div>
  );
}
TSX

cat > README.md <<'MD'
Rota enhancements (ready-to-use files)

Files created:
- src/types.ts
- src/utils.ts
- src/components/RotaApp.tsx
- src/components/ClinicRota.tsx
- src/components/OncallRota.tsx

Quick start:
1. Install dependencies (if using npm):
   npm install xlsx
   or with yarn:
   yarn add xlsx

2. Import/use the component in your app, e.g.:
   import RotaApp from "./components/RotaApp";

   and render <RotaApp /> somewhere in your app.

3. Start your dev server (e.g. npm run dev). Note: these files use TypeScript (.tsx). If your project is plain JS, rename .tsx -> .jsx and remove types, or ask me for a JS conversion.

4. Optional: Commit to a branch:
   git checkout -b feature/rota-enhancements
   git add src README.md
   git commit -m "feat: rota enhancements (reset, csv, print, excel, ts)"
   git push -u origin feature/rota-enhancements

If you want a single-file JS version (no TypeScript) or a ZIP/patch instead, tell me and I will provide it.
MD

chmod +x src/components/*.tsx || true
echo "Done. Files written to src/. Run 'npm install xlsx' and import src/components/RotaApp.tsx into your app."
