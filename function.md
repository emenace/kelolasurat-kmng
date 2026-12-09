# Functional Documentation — Aplikasi Layanan Kepegawaian Kemenag Kota Metro

**Aplikasi Layanan Kepegawaian Kemenag Kota Metro** (*Sistem Tata Kelola Surat*) is an internal correspondence and personnel administration system for the Kantor Kementerian Agama Kota Metro. It centralizes outgoing mail registration, employee master data management, assignment letter creation and printing, annual leave decree and leave request form generation, and document legalization logging.

---

## 1. System Overview & Use Case Matrix

| # | Functional Area | Primary Use Cases | Key Users / Actors |
| :--- | :--- | :--- | :--- |
| 1 | **Authentication & Session Access** | Sign in with credentials, toggle password visibility, enforce protected access, sign out | Internal Staff / Admin |
| 2 | **Main Dashboard** | Access core modules via quick-navigation cards, return from modules, sign out | Internal Staff / Admin |
| 3 | **Outgoing Mail (*Surat Keluar*)** | Register outgoing correspondence, auto-number letters, edit/delete entries, search/filter, export PDF & Excel | Personnel / Mail Admin |
| 4 | **Employee Master Data (*Data Pegawai*)** | View & filter employee directory, unlock Edit Mode via Pass Key (*Kode Kunci*), add/edit/delete employees, bulk CSV import with auto-backup, export PDF & Excel | Personnel Admin |
| 5 | **Assignment Letters (*Surat Tugas*)** | Create multi-employee assignment letters with employee autocomplete, auto-log to *Surat Keluar*, edit/delete letters, preview/print/download official F4 PDF | Personnel Admin |
| 6 | **Leave Decree & Request Form (*SK Cuti* & *Formulir Cuti*)** | Create leave decrees with employee & supervisor autocomplete, auto-calculate or manually enter leave dates, edit/delete records, generate official *SK Cuti* & BKN *Formulir Cuti* PDFs | Personnel Admin |
| 7 | **Document Legalization (*Legalisir*)** | Register legalized documents, edit/delete entries, search/filter/reorder columns, export PDF & Excel *(standalone screen not linked on the Main Dashboard)* | Personnel / Legalization Admin |

---

## 2. Cross-Module Data & Workflow Overview

The modules share data through three functional relationships designed to reduce manual re-typing while preserving historical document accuracy:

1. **Employee Lookup Source (`DataPegawai` → *Surat Tugas* & *SK Cuti*)**:
   - Both *Surat Tugas* (for assigned employees) and *SK Cuti* (for both the applicant employee and their direct supervisor / *Atasan Langsung*) read live employee records from `DataPegawai` to provide instant name-based autocomplete suggestions.
2. **Sequential Letter Numbering (`surat_keluar` → *Surat Tugas*)**:
   - When creating a new *Surat Tugas*, the system inspects the highest numeric `nomor_urut` in `surat_keluar` and pre-fills the next available number (`max + 1`) as the default letter number.
3. **Automatic Outgoing Mail Logging (*Surat Tugas* → `surat_keluar`)**:
   - Saving a new *Surat Tugas* automatically creates a corresponding summary record in `surat_keluar` (`B-<surat_nomor>`, origin `Kepegawaian`, remark `Generate Aplikasi`) so the outgoing mail registry stays synchronized without double entry.
4. **Point-in-Time Snapshotting**:
   - When an employee or supervisor is selected via autocomplete in *Surat Tugas* or *SK Cuti*, their details (name, NIP, rank, grade, position, tenure) are copied directly into the letter or leave record at save time. Future edits or CSV replacements in `DataPegawai` do not alter previously issued letters or decrees.

```mermaid
flowchart LR
    Login["Authentication & Session"] --> Dashboard["Main Dashboard"]
    Dashboard --> SK["Surat Keluar (Outgoing Mail)"]
    Dashboard --> DP["Data Pegawai (Employee Master)"]
    Dashboard --> ST["Surat Tugas (Assignment Letter)"]
    Dashboard --> SC["SK Cuti (Leave Decree & Form)"]
    Legalisir["Legalisir (Standalone Registry)"]

    DP -- "Autocomplete lookup (Pegawai)" --> ST
    DP -- "Autocomplete lookup (Pegawai & Atasan)" --> SC
    SK -- "Next sequence number (max + 1)" --> ST
    ST -- "Auto-logs outgoing letter on create" --> SK
```

---

## 3. Module 1: Authentication & Session Access

### 3.1 Use Cases
- **Sign In**: Authenticate with a valid `Username` and `Password` to gain access to the application.
- **Toggle Password Visibility**: Show or mask the password characters while typing.
- **Automatic Access Protection**: Prevent unauthenticated users from opening any operational screen or accessing system data.
- **Sign Out**: End the active session and return to the Login screen.

### 3.2 How the Function Works & Flow
1. **Access Check**: Whenever a user visits any application screen or triggers a data action without an active valid session, the system blocks access and redirects the user to the Login screen (or rejects the data action as unauthorized).
2. **Credential Entry**:
   - The user enters `Username` and `Password` on the Login screen.
   - Clicking the eye icon toggles the `Password` field between masked and plain text.
   - Submitting empty fields is blocked immediately with the validation message: *"Username dan password harus diisi"*.
3. **Verification & Session Creation**:
   - The system checks the entered credentials against the configured system credentials.
   - On mismatch, the system displays *"Username atau password salah"*.
   - On match, the system creates an active session valid for **1 hour** and redirects the user to the Main Dashboard.
4. **Session Expiration & Logout**:
   - If a session exceeds its 1-hour lifetime, it is automatically invalidated on the next access check, requiring the user to sign in again.
   - Clicking **Logout** on the Main Dashboard immediately clears the active session and redirects to the Login screen.

### 3.3 Database & Data Saving Behavior
- Active sessions are temporary (1-hour lifetime, cleared upon expiration or logout) and are **not** stored in persistent database tables.

---

## 4. Module 2: Main Dashboard

### 4.1 Use Cases
- **Navigate to Modules**: Launch any of the four primary operational modules from a single landing screen.
- **Return to Dashboard**: Navigate back from any module screen via the top-bar **Kembali** link.
- **Sign Out**: End the current session using the **Logout** button.

### 4.2 How the Function Works & Flow
1. After signing in, the user lands on the Main Dashboard (*Selamat Datang — Sistem Layanan Kepegawaian Internal Kantor Kementerian Agama Kota Metro*).
2. Four module cards are displayed:
   - **Surat Keluar** — opens Outgoing Mail Management.
   - **Data Pegawai** — opens Employee Master Data.
   - **Buat Surat Tugas** — opens Assignment Letter Management.
   - **Buat SK Cuti** — opens Leave Decree & Leave Request Form Management.
3. Note: The **Legalisir** registry module is available in the system via its direct path, though it does not currently have a card on the Main Dashboard.

---

## 5. Module 3: Outgoing Mail Management (*Surat Keluar*)

### 5.1 Use Cases
- **Register Outgoing Mail**: Record a new outgoing letter with automatic sequence numbering.
- **Edit Outgoing Mail**: Modify any field of an existing outgoing mail record.
- **Delete Outgoing Mail**: Permanently remove a record after confirmation.
- **Search & Filter**: Search globally across all fields or filter individual columns.
- **Export Registry**: Download the outgoing mail table as a landscape PDF or Excel spreadsheet.

### 5.2 How the Function Works
- **Default Date**: *Tanggal Surat* automatically defaults to today's date upon loading and after resetting the form.
- **Automatic Numbering**:
  - When the table loads data, it scans all existing rows for the highest numeric `nomor_urut`, pre-fills `nomor_urut` with `max + 1`, and pre-fills `nomor_surat` with `B-<nomor_urut>`.
  - Typing in the *Nomor Urut* field dynamically updates *Nomor Surat* to `B-<value>` (which the user can still customize manually).
- **Input Manual Checkbox**:
  - Checking **Input Manual** automatically fills *Keterangan* with `"Input Manual"`.
  - Unchecking it clears *Keterangan* only if its value is still `"Input Manual"`.
- **Required Fields**: `nomor_urut`, `tanggal_surat`, `nomor_surat`, `asal_surat`, `tujuan`, and `isi_surat` are required; `keterangan` is optional.
- **Table Display & Controls**:
  - Records are sorted newest first (`id` descending) with local pagination (25, 50, 100, or All rows; default 25).
  - Supports a global search box (matches substring across any field in a row) and per-column header filters on all data columns.
- **Export**:
  - **Export PDF**: Downloads `data-surat-keluar.pdf` in landscape orientation titled *"Data Surat Keluar"*.
  - **Export Excel**: Downloads `data-surat-keluar.xlsx` with worksheet name *"Surat Keluar"*.

### 5.3 Functional Flows
1. **Create Flow**:
   - User reviews pre-filled `nomor_urut`, `tanggal_surat`, and `nomor_surat`, fills *Asal Surat*, *Tujuan*, *Isi Surat / Perihal*, and optional *Keterangan*, then clicks **Simpan Data**.
   - System saves the record, shows *"Data berhasil disimpan!"*, resets the form, reloads the table, and recalculates the next `nomor_urut` and `nomor_surat`.
2. **Edit Flow**:
   - User clicks **Edit** on a table row; all 7 fields populate the form, the submit button changes to **Update Data**, and **Batal Edit** appears.
   - Submitting saves changes to the existing record, resets the form back to create mode, and refreshes the table. Clicking **Batal Edit** discards changes and resets the form.
3. **Delete Flow**:
   - User clicks **Hapus** on a row and confirms the prompt (*"Apakah Anda yakin ingin menghapus data ini?"*). The record is deleted and the table refreshes.

### 5.4 How the Database Saves Data
- **Database & Table**: **Main Correspondence Database** → table `surat_keluar`.
- **Table Structure**:

| Column | Purpose | Notes |
| :--- | :--- | :--- |
| `id` | Unique internal record identifier | Auto-increment primary key |
| `nomor_urut` | Sequential mail number | Used to compute next `max + 1` number |
| `tanggal_surat` | Date of the letter | Stored as date (`YYYY-MM-DD`) |
| `nomor_surat` | Official letter number | Typically formatted `B-<nomor_urut>` |
| `asal_surat` | Originating unit / sender | Text |
| `tujuan` | Recipient / destination | Text |
| `isi_surat` | Subject / summary of letter contents | Text |
| `keterangan` | Additional notes / source tag | e.g., `"Input Manual"`, `"Generate Aplikasi"` |

- **Save Behavior**:
  - **Create**: Inserts a new row into `surat_keluar` and assigns a new auto-increment `id`.
  - **Update**: Updates all 7 data columns for the row matching `id`.
  - **Delete**: Permanently deletes the row matching `id`.
  - **Cross-Module Writes**: Creating a new *Surat Tugas* automatically inserts a summary row into `surat_keluar`.

---

## 6. Module 4: Employee Master Data (*Data Pegawai*)

### 6.1 Use Cases
- **View & Filter Roster**: Browse the employee directory, filter by work unit (*Satuan Kerja*), and search by name or job title.
- **Authorize Edit Mode**: Unlock data modification capabilities using a security Pass Key (*Kode Kunci*).
- **Add / Edit / Delete Employee**: Maintain individual employee records while in Edit Mode.
- **Bulk Import CSV**: Replace the entire employee roster from a semicolon-delimited CSV file with automatic pre-import database backup.
- **Export Roster**: Download the currently visible table view as a landscape PDF or Excel file.

### 6.2 How the Function Works
- **Two Operating Modes**:
  1. **View Mode (Default)**:
     - Read-only table sorted ascending by `NO`.
     - Displays 9 summary columns: `NO`, `NAMA`, `NIP BARU`, `SATKER`, `PANGKAT`, `GOLRU`, `JABATAN`, `TGL LAHIR`, `TMT PENSIUN`.
     - Local pagination with options 25, 50, 100, or All rows (default 25).
  2. **Edit Mode (Pass-Key Protected)**:
     - Clicking **Update Data** opens the *Otorisasi Perubahan Data* modal prompting for the *Kode Kunci*.
     - If the key does not match the configured pass key, access is denied with *"Kode kunci tidak sesuai, perubahan tidak diperbolehkan"*.
     - On valid verification, the screen enters Edit Mode:
       - Reveals **Tambah Data** and **Import CSV** buttons.
       - Changes the mode button to **Selesai Edit**.
       - Expands the table to show all 18 editable columns (hiding `FORMATTED NIP`, which is auto-synchronized from `NIP BARU`) plus a frozen **EDIT** action column containing **Edit** and **Hapus** buttons.
       - Pagination options adjust to 10, 25, 50, 100, or All rows (default 25).
- **Filtering & Search**:
  - The *Satker* dropdown is dynamically populated with sorted unique `SATKER` values from the loaded dataset.
  - Typing in the search box matches `NAMA` or `JABATAN` (case-insensitive) and combines with the selected `SATKER` filter.
- **Auto-Synchronized Field (`FORMATTED NIP`)**:
  - Whenever an employee record is added, updated, or imported via CSV, `FORMATTED NIP` is automatically set to the exact value of `NIP BARU`.
- **Bulk CSV Import Rules**:
  - Accepts `.csv` files delimited by semicolons (`;`).
  - Handles quoted fields containing embedded newlines or escaped quotes (`""`), normalizing line breaks and consecutive whitespace into single spaces.
  - Rejects missing files, files with fewer than 2 records (no data rows), or empty parsed row sets.
  - Maps either `KET.` or `KET` from the CSV header into the `KET` column, and copies `NIP BARU` into `FORMATTED NIP`.
  - Automatically creates a full dated backup copy of the existing employee database before clearing old rows and inserting the new dataset.
- **Export**:
  - **Export PDF**: Downloads `Data_Pegawai.pdf` in landscape orientation titled *"Daftar Data Pegawai Kemenag Metro"*.
  - **Export Excel**: Downloads `Data_Pegawai.xlsx` with worksheet name *"Data Pegawai"*.

### 6.3 Functional Flows
1. **View & Filter Flow**: Screen loads all employees ordered by `NO` ascending → user optionally selects a *Satker* and/or types a name/position keyword → table updates immediately.
2. **Unlock Edit Mode Flow**: User clicks **Update Data** → enters *Kode Kunci* → clicks **Verifikasi** → upon match, modal closes and Edit Mode activates. Clicking **Selesai Edit** returns to View Mode.
3. **Add Employee Flow**: In Edit Mode, user clicks **Tambah Data** → fills the 18-field form → clicks **Simpan Data** → record is saved, modal closes, and table reloads.
4. **Edit Employee Flow**: User clicks **Edit** on a row → edit modal opens pre-filled with the employee's 18 fields → user edits values and clicks **Simpan Perubahan** → record is updated by `NO`, modal closes, and table reloads.
5. **Delete Employee Flow**: User clicks **Hapus** on a row → confirms *"Yakin ingin menghapus data: [NAMA]?"* → record is deleted by `NO` and table reloads.
6. **Bulk CSV Import Flow**:
   - User clicks **Import CSV** → selects a `.csv` file → clicks **Impor Sekarang**.
   - System parses the CSV, creates a dated database backup (`DDMMYYYY`), deletes all existing rows in `DataPegawai`, inserts every parsed row, and displays the count of imported rows along with the backup filename before closing the modal and reloading the table.

### 6.4 How the Database Saves Data
- **Database & Table**: **Employee Master Database** → table `DataPegawai`.
- **Table Structure (19 Columns)**:

| Column | Purpose | Notes |
| :--- | :--- | :--- |
| `NO` | Employee sequence number | Used as the lookup identifier for Edit and Delete |
| `NAMA` | Employee full name | Text |
| `NIP LAMA` | Legacy employee ID | Text |
| `NIP BARU` | Current 18-digit NIP | Text |
| `FORMATTED NIP` | Standardized NIP display | Auto-synced from `NIP BARU` on Add, Edit, and Import |
| `GOLRU` | Rank group/code (e.g., `IV/a`) | Text |
| `PANGKAT` | Rank title | Text |
| `TMT GOLRU` | Effective date of rank | Text (`YYYY-MM-DD`) |
| `SATKER` | Work unit (*Satuan Kerja*) | Used to populate the *Satker* filter dropdown |
| `JABATAN` | Job position / title | Text |
| `TMT JABATAN` | Effective date of position | Text (`YYYY-MM-DD`) |
| `THN` | Years of service (*Masa Kerja Tahun*) | Integer; copied to *SK Cuti* tenure |
| `BLN` | Months of service (*Masa Kerja Bulan*) | Integer; copied to *SK Cuti* tenure |
| `PENDIDIKAN TERAKHIR` | Latest educational institution | Text |
| `THN PENDIDIKAN` | Graduation year | Integer |
| `JENIS PENDIDIKAN` | Education level/type (e.g., `S-1/Sarjana`) | Text |
| `TGL LAHIR` | Date of birth | Text (`YYYY-MM-DD`) |
| `TMT PENSIUN` | Retirement effective date | Text (`DD-MM-YYYY`) |
| `KET` | Remarks | Maps CSV `KET.` or `KET` |

- **Save & Backup Behavior**:
  - **Add / Edit / Delete**: Operates directly on `DataPegawai`; Edit and Delete target rows by `WHERE "NO" = ?`.
  - **CSV Import**:
    1. Creates a point-in-time backup copy of the existing employee database stamped with the current date (`DDMMYYYY`, e.g., `13072026`).
    2. Deletes all rows from `DataPegawai`.
    3. Inserts all rows from the uploaded CSV in sequence.

---

## 7. Module 5: Assignment Letter Management & Document Generation (*Surat Tugas*)

### 7.1 Use Cases
- **Create Assignment Letter**: Draft and save an assignment letter for one or more employees, automatically logging it in Outgoing Mail.
- **Edit Assignment Letter**: Modify letter details, activity details, or the list of assigned employees.
- **Delete Assignment Letter**: Remove an assignment letter and its linked employee assignments.
- **Search Records**: Filter saved assignment letters by letter number or activity name.
- **Generate, Print & Download Official Letter**: Render an official F4-sized *Surat Tugas* with letterhead, QR code, and signature/stamp for browser printing or PDF download.

### 7.2 How the Function Works
- **4-Section Input Form**:
  1. **Data Surat Tugas**:
     - `surat_nomor`: Pre-filled on load from `max(surat_keluar.nomor_urut) + 1` (editable).
     - `surat_tanggal`: Defaults to today; automatically extracts numeric `surat_bulan` (month) and `surat_tahun` (year) when saving.
  2. **Dasar Surat Tugas** (Legal/Reference Basis): `dasar_pengirim` (sender), `dasar_nomor` (reference number), `dasar_tanggal` (reference date), `dasar_perihal` (subject).
  3. **Detail Kegiatan** (Activity Details): `kegiatan_nama` (activity name), `kegiatan_haritanggal` (date), `kegiatan_waktu` (time), `kegiatan_tempat` (venue).
  4. **Pegawai yang Ditugaskan** (Assigned Employees):
     - Clicking **+ Tambah** appends a new employee row. Each row can be removed individually.
     - Each row has an autocomplete search input (*Cari Nama Pegawai*) that filters `DataPegawai` by `NAMA` and shows up to 10 matching suggestions (`NAMA - NIP BARU`).
     - Selecting a suggestion auto-fills `nama`, `nip`, `pangkat`, `golongan`, and `jabatan` into editable fields.
     - Total number of rows is automatically counted and stored as `pegawai_jumlah`.
- **Table & Search**:
  - Displays `surat_nomor`, `kegiatan_nama`, `kegiatan_haritanggal`, `pegawai_jumlah`, and action buttons (**Edit**, **Cetak**, **Hapus**), ordered newest first (`id` descending), 25 rows per page.
  - Global search filters rows where `surat_nomor` or `kegiatan_nama` matches the search term.
- **Official Document Generation (*Cetak*)**:
  - Opens the document preview in a new tab sized for **F4 paper** (`215.9 mm × 330.2 mm`) with action buttons: **Tutup** (Close), **Download PDF** (`Surat_Tugas_<surat_nomor>.pdf`), and **Cetak (Browser)** (Print).
  - **Generated Layout**:
    - Official *Kementerian Agama Republik Indonesia — Kantor Kementerian Agama Kota Metro* letterhead with logo, address, phone, website, and email.
    - Title *SURAT TUGAS* and formatted official number: `NOMOR: B- <surat_nomor>/Kk.08.10.1/ KP.07.1/<surat_bulan>/<surat_tahun>`.
    - *Menimbang* clauses referencing `kegiatan_nama` and *Dasar* clause referencing `dasar_pengirim`, `dasar_nomor`, Indonesian-formatted `dasar_tanggal`, and `dasar_perihal`.
    - Numbered *Kepada* table listing each assigned employee's `nama`, `nip`, `pangkat`, `golongan`, and `jabatan`.
    - Activity schedule formatting `kegiatan_haritanggal` into Indonesian day and date (e.g., *Senin, 12 Mei 2026*), `kegiatan_waktu` with `WIB`, and `kegiatan_tempat`.
    - Closing instruction, left-aligned QR code, and right-aligned signature/stamp block (*Metro, [date]*, *Kepala*, stamp/signature image, *Abdul Haris*).

### 7.3 Functional Flows
1. **Create Flow**:
   - System loads employee master list for autocomplete and fetches the next letter number from `surat_keluar`.
   - User fills Sections 1–3, adds one or more employees in Section 4 (via autocomplete or manual entry), and clicks **Simpan Surat Tugas**.
   - System saves the letter, saves assigned employees, automatically inserts a summary entry into `surat_keluar`, resets the form, reloads the next letter number, and refreshes the table.
2. **Edit Flow**:
   - User clicks **Edit** on a row → system loads the letter and its child employee rows into the form and reveals **Batal Edit**.
   - User updates any details or adds/removes employee rows and submits → system updates the record, resets the form, and refreshes the table.
3. **Delete Flow**:
   - User clicks **Hapus** → confirms *"Yakin ingin menghapus data ini?"* → record is deleted and table refreshes.
4. **Print / PDF Flow**:
   - User clicks **Cetak** on a row → document preview opens in a new tab using the saved letter ID → user clicks **Download PDF** or **Cetak (Browser)**.

### 7.4 How the Database Saves Data
- **Database & Tables**: **Assignment Letter Database** → parent table `surat_tugas` and child table `surat_tugas_pegawai`.
- **Parent Table `surat_tugas` (14 Columns)**:

| Column | Purpose |
| :--- | :--- |
| `id` | Auto-increment primary key |
| `surat_nomor` | Assignment letter sequence number |
| `surat_tanggal` | Letter date (`YYYY-MM-DD`) |
| `surat_bulan` | Two-digit month extracted from `surat_tanggal` |
| `surat_tahun` | Four-digit year extracted from `surat_tanggal` |
| `dasar_pengirim` | Reference letter sender |
| `dasar_nomor` | Reference letter number |
| `dasar_tanggal` | Reference letter date |
| `dasar_perihal` | Reference letter subject |
| `kegiatan_nama` | Activity / event name |
| `kegiatan_haritanggal` | Activity date |
| `kegiatan_waktu` | Activity start time |
| `kegiatan_tempat` | Activity venue |
| `pegawai_jumlah` | Total count of assigned employees |

- **Child Table `surat_tugas_pegawai` (7 Columns)**:

| Column | Purpose | Notes |
| :--- | :--- | :--- |
| `id` | Auto-increment primary key | |
| `surat_tugas_id` | Links employee row to parent letter | Foreign key to `surat_tugas(id)` with `ON DELETE CASCADE` |
| `nama` | Employee name snapshot | Copied at save time |
| `nip` | Employee NIP snapshot | Copied at save time |
| `pangkat` | Employee rank snapshot | Copied at save time |
| `golongan` | Employee grade snapshot | Copied at save time |
| `jabatan` | Employee position snapshot | Copied at save time |

- **Exact Save Lifecycle**:
  - **Create**:
    1. Inserts the parent row into `surat_tugas`.
    2. Inserts each employee object into `surat_tugas_pegawai` linked to the newly created `surat_tugas_id`.
    3. Automatically inserts a summary record into `surat_keluar` in the Main Correspondence Database with:
       - `nomor_urut`: `surat_nomor`
       - `tanggal_surat`: `surat_tanggal`
       - `nomor_surat`: `"B-" + surat_nomor`
       - `asal_surat`: `"Kepegawaian"`
       - `tujuan`: `"-"`
       - `isi_surat`: `"Surat Tugas " + kegiatan_nama`
       - `keterangan`: `"Generate Aplikasi"`
  - **Update**:
    1. Updates the parent row in `surat_tugas`.
    2. Deletes all existing rows in `surat_tugas_pegawai` for that `surat_tugas_id`.
    3. Re-inserts the current employee list into `surat_tugas_pegawai`.
    - *Note*: Updating a *Surat Tugas* does **not** modify the previously auto-logged entry in `surat_keluar`.
  - **Delete**:
    - Deletes the parent row from `surat_tugas` (associated rows in `surat_tugas_pegawai` are linked via `ON DELETE CASCADE`; the previously auto-logged entry in `surat_keluar` remains in the correspondence log).

---

## 8. Module 6: Leave Decree & Leave Request Form (*SK Cuti* & *Formulir Cuti*)

### 8.1 Use Cases
- **Create Leave Decree**: Record an annual leave request and decree for an employee with automatic employee/supervisor lookup and automatic or manual date calculation.
- **Edit / Delete Leave Decree**: Update or remove saved leave records.
- **Search Records**: Filter leave records by decree number, employee name, or leave reason.
- **Generate *SK Cuti* PDF**: Preview, print, or download the official Head of Office Leave Decree (*Keputusan Kepala Kantor*) in F4 format.
- **Generate *Formulir Cuti* PDF**: Preview, print, or download the official BKN Leave Request Form (*Formulir Permintaan dan Pemberian Cuti — Anak Lampiran I.b*) in F4 format.

### 8.2 How the Function Works
- **3-Section Input Form (with Required-Field Validation)**:
  1. **Nomor Surat Cuti**:
     - `cuti_nomor`: Pre-filled on load from `max(sk_cuti.cuti_nomor) + 1` (editable, required).
     - `cuti_createdate`: Defaults to today (required); automatically extracts `cuti_tahun` (year) on save.
  2. **Data Pegawai**:
     - Autocomplete search (*Cari Nama Pegawai*) queries `DataPegawai` by `NAMA` and shows up to 10 matches.
     - Selecting an employee reveals a summary box (*Nama*, *NIP*, *Pangkat*, *Golongan*, *Jabatan*) and stores hidden snapshot values including tenure (`THN` → `pegawai_m_t`, `BLN` → `pegawai_m_b`).
  3. **Data Cuti**:
     - `cuti_alasan`: Reason for leave (required).
     - **Date Mode Toggle (*Input Tanggal Secara Manual*)**:
       - **Unchecked (Default)**: Displays *Tanggal Awal Cuti* (`cuti_startdate`) and *Tanggal Akhir Cuti* (`cuti_enddate`). Selecting both dates automatically calculates inclusive duration: `cuti_daylong = (end - start) + 1` days (if positive).
       - **Checked**: Hides the date pickers and displays *Tanggal Cuti Manual* (`cuti_tanggalmanual`, e.g., `"1 s.d 15 Mei 2026"`); duration `cuti_daylong` is entered manually.
     - `cuti_daylong`: Leave duration in days (required).
     - `cuti_alamatcuti`: Address during leave (required).
     - `cuti_nohp`: Phone number (required).
     - `pegawai_unitkerja`: Work unit (required).
     - **Atasan Langsung** (Direct Supervisor):
       - Autocomplete search (*Atasan Langsung*) queries `DataPegawai` by `NAMA` (top 10 matches), displaying a summary box (*Nama*, *NIP*) and storing `atasan_nama` and `atasan_nip`.
       - `cuti_atasan_jabatan`: Supervisor's job title (defaults to `"Kepala"` on initial load, required).
- **Table & Search**:
  - Displays `cuti_nomor`, `pegawai_nama`, `cuti_startdate`, `cuti_enddate`, `cuti_daylong`, `cuti_alasan`, and 4 action buttons (**Edit**, **Cetak**, **Formulir**, **Hapus**), ordered newest first (`id` descending), 25 rows per page.
  - Global search filters by `cuti_nomor`, `pegawai_nama`, or `cuti_alasan`.
- **Generated Documents (Both F4 Paper `215.9 mm × 330.2 mm` with *Tutup*, *Download PDF*, and *Cetak (Browser)* controls)**:
  1. **SK Cuti (*Cetak* button → `SK_Cuti_<cuti_nomor>.pdf`)**:
     - Header: Kemenag logo, *KEPUTUSAN KEPALA KANTOR KEMENTERIAN AGAMA KOTA METRO*, and `Nomor : <cuti_nomor> Tahun <cuti_tahun>`.
     - Title: *TENTANG PEMBERIAN CUTI PEGAWAI NEGERI SIPIL*.
     - *Menimbang* and *Mengingat* (citing UU No. 5/2014, PP No. 11/2017, and Peraturan BKN No. 7/2021).
     - *MEMUTUSKAN* (*Menetapkan*, *KESATU*, *KEDUA*, *KETIGA*): Displays `pegawai_nama`, `pegawai_nip`, `pegawai_pangkat (pegawai_golongan)`, `cuti_daylong hari`, and the leave date range—rendering `cuti_tanggalmanual` if populated, otherwise Indonesian-formatted `<cuti_startdate> s.d <cuti_enddate>`.
     - Signature block: *Ditetapkan di Kota Metro*, *Pada Tanggal : [formatted cuti_createdate]*, *Kepala*, stamp/signature image, *Abdul Haris*.
     - *Tembusan*: 1. KPPN Kota Metro, 2. Yang Bersangkutan.
  2. **Formulir Cuti (*Formulir* button → `Formulir_Cuti_<cuti_nomor>.pdf`)**:
     - Official BKN format (*ANAK LAMPIRAN I.b PERATURAN BADAN KEPEGAWAIAN NEGARA REPUBLIK INDONESIA*) addressed to *Yth. Kepala Kantor Kemenag Kota Metro Di Metro*, dated `cuti_createdate`.
     - **Section I — Data Pegawai**: Name, NIP, Position, Tenure (`<pegawai_m_t> Tahun <pegawai_m_b> Bulan`, defaulting to `0` if blank), and Unit Kerja.
     - **Section II — Jenis Cuti Yang Diambil**: Displays all 6 civil service leave types with **1. CUTI TAHUNAN** pre-marked with `V`.
     - **Section III — Alasan Cuti**: Displays `cuti_alasan`.
     - **Section IV — Lamanya Cuti**: Displays `cuti_daylong` days, start date, and end date formatted in Indonesian.
     - **Section V — Catatan Cuti**: Leave balance table (`N-2`, `N-1`, `N`) and list of other leave categories for manual/HR completion.
     - **Section VI — Alamat Selama Menjalankan Cuti**: Displays `cuti_alamatcuti`, `cuti_nohp`, and employee signature block (`pegawai_nama`, `pegawai_nip`).
     - **Section VII — Pertimbangan Atasan Langsung**: Approval checkboxes (*DISETUJUI*, *PERUBAHAN*, *DITANGGUHKAN*, *TIDAK DISETUJUI*) and supervisor signature block (`cuti_atasan_jabatan`, `atasan_nama`, `atasan_nip`).
     - **Section VIII — Keputusan Pejabat Yang Berwenang Memberikan Cuti**: Approval checkboxes and Head of Office signature block (*Kepala Kantor Kemenag Kota Metro, H. ABDUL HARIS, S.Ag.,M.H.I., NIP. 197311252000031001*).
     - Footer *Catatan* explaining form symbols (`*`, `**`, `***`, `N`, `N-1`).

### 8.3 Functional Flows
1. **Create Flow**:
   - System loads `DataPegawai` for autocomplete and fetches the next `cuti_nomor`.
   - User searches and selects the employee and direct supervisor, fills leave details (auto-calculated or manual date mode), and clicks **Simpan SK Cuti**.
   - Form validates required fields; upon valid submission, saves the record, resets the form, recalculates the next `cuti_nomor`, and refreshes the table.
2. **Edit Flow**:
   - User clicks **Edit** on a row → system loads all saved fields, restores the employee and supervisor summary boxes, and sets the date toggle to manual mode if `cuti_tanggalmanual` is non-empty (or date-picker mode otherwise).
   - Submitting updates the existing record and refreshes the table.
3. **Delete Flow**:
   - User clicks **Hapus** → confirms *"Yakin ingin menghapus data ini?"* → record is deleted and table refreshes.
4. **Document Generation Flow**:
   - Clicking **Cetak** opens the *SK Cuti* preview; clicking **Formulir** opens the *Formulir Cuti* preview. Both allow PDF download or direct browser printing.

### 8.4 How the Database Saves Data
- **Database & Table**: **Leave Decree Database** → table `sk_cuti`.
- **Table Structure (22 Columns)**:

| Column | Purpose | Notes |
| :--- | :--- | :--- |
| `id` | Auto-increment primary key | |
| `cuti_nomor` | Leave decree number | Used to compute next `max + 1` |
| `cuti_createdate` | Decree/form creation date (`YYYY-MM-DD`) | |
| `cuti_tahun` | Decree year | Extracted from `cuti_createdate` |
| `cuti_alasan` | Reason for leave | |
| `cuti_startdate` | Leave start date (`YYYY-MM-DD`) | |
| `cuti_enddate` | Leave end date (`YYYY-MM-DD`) | |
| `cuti_daylong` | Duration in days | Integer |
| `cuti_tanggalmanual` | Manual date range string | Empty string if manual mode is unchecked |
| `pegawai_nama` | Applicant name snapshot | Copied from `DataPegawai` |
| `pegawai_nip` | Applicant NIP snapshot | Copied from `DataPegawai` |
| `pegawai_pangkat` | Applicant rank snapshot | Copied from `DataPegawai` |
| `pegawai_golongan` | Applicant grade snapshot | Copied from `DataPegawai` |
| `pegawai_jabatan` | Applicant position snapshot | Copied from `DataPegawai` |
| `pegawai_unitkerja` | Applicant work unit | Entered on form |
| `pegawai_m_t` | Tenure years snapshot | Copied from `DataPegawai.THN` |
| `pegawai_m_b` | Tenure months snapshot | Copied from `DataPegawai.BLN` |
| `atasan_nama` | Direct supervisor name snapshot | Copied from `DataPegawai` |
| `atasan_nip` | Direct supervisor NIP snapshot | Copied from `DataPegawai` |
| `cuti_atasan_jabatan` | Direct supervisor title | Entered on form (default `"Kepala"`) |
| `cuti_alamatcuti` | Address during leave | |
| `cuti_nohp` | Contact phone number | |

- **Save Behavior**:
  - **Create / Update / Delete**: Operates exclusively on `sk_cuti` by `id`. Unlike *Surat Tugas*, creating an *SK Cuti* does **not** automatically write to `surat_keluar`.

---

## 9. Module 7: Document Legalization Registry (*Legalisir*)

### 9.1 Use Cases
- **Register Document Legalization**: Log legalized documents with sequence number, date, legalization number, owner name/NIP, signing official, and notes.
- **Edit / Delete Entry**: Update or remove existing legalization log entries.
- **Search, Filter & Reorder**: Search globally, filter individual columns, and drag to reorder table columns.
- **Export Registry**: Download the legalization table as a landscape PDF or Excel spreadsheet.

### 9.2 How the Function Works
- **Availability**: Complete standalone operational screen (not currently linked on the Main Dashboard navigation cards).
- **Form Behavior**:
  - *Tanggal Surat* defaults to today's date.
  - On data load, the system finds the highest numeric `nomor_urut` and displays `max + 1` as a placeholder hint in the *Nomor Urut* field (values for *Nomor Urut* and *Nomor Legalisir* are entered manually without automatic prefix generation).
  - Required fields: `nomor_urut`, `tanggal_surat`, `nomor_legalisir`, `nama_nip`, `yang_menandatangani`; `keterangan` is optional.
- **Table & Export**:
  - Displays records newest first (`id` descending) with pagination (25, 50, 100, or All rows; default 25), movable columns, per-column header filters, global search across all fields, and icon-based **Edit** / **Delete** actions.
  - **Export PDF**: Downloads `data-legalisir.pdf` in landscape orientation titled *"Data Legalisir"*.
  - **Export Excel**: Downloads `data-legalisir.xlsx` with worksheet name *"Legalisir"*.

### 9.3 Functional Flows
1. **Create Flow**: User fills the form and clicks **Simpan Data** → shows *"Data berhasil disimpan!"*, resets form, and reloads table (updating the `nomor_urut` placeholder hint).
2. **Edit Flow**: User clicks the edit icon on a row → form populates, submit button switches to **Update Data**, and **Batal Edit** appears → submitting updates the record and refreshes the table.
3. **Delete Flow**: User clicks the delete icon → confirms *"Apakah Anda yakin ingin menghapus data ini?"* → record is deleted and table refreshes.

### 9.4 How the Database Saves Data
- **Database & Table**: **Main Correspondence Database** → table `legalisir`.
- **Table Structure (7 Columns)**:

| Column | Purpose | Notes |
| :--- | :--- | :--- |
| `id` | Auto-increment primary key | |
| `nomor_urut` | Sequential registry number | Used to calculate `max + 1` placeholder hint |
| `tanggal_surat` | Legalization date | Stored as date (`YYYY-MM-DD`) |
| `nomor_legalisir` | Official legalization number | Text |
| `nama_nip` | Document owner's name and NIP | Text |
| `yang_menandatangani` | Signing official | Text |
| `keterangan` | Additional notes (e.g., document type) | Optional text |

---

## 10. Summary of Database Entities & Data Persistence Rules

| Logical Database | Table Name | Key Identifier | Primary Module(s) | Special Persistence Rules |
| :--- | :--- | :--- | :--- | :--- |
| **Main Correspondence Database** | `surat_keluar` | `id` (auto-increment) | *Surat Keluar*, *Surat Tugas* | Receives direct entries from *Surat Keluar* and automatic entries when a new *Surat Tugas* is created; supplies `max(nomor_urut) + 1` to *Surat Keluar* and *Surat Tugas* |
| **Main Correspondence Database** | `legalisir` | `id` (auto-increment) | *Legalisir* | Standalone registry; computes `max(nomor_urut) + 1` as a form hint |
| **Employee Master Database** | `DataPegawai` | `NO` (used for Edit/Delete) | *Data Pegawai*, *Surat Tugas*, *SK Cuti* | Auto-syncs `FORMATTED NIP` from `NIP BARU`; CSV import creates a dated backup (`DDMMYYYY`), clears all rows, and bulk-inserts new rows |
| **Assignment Letter Database** | `surat_tugas` | `id` (auto-increment) | *Surat Tugas* | Parent letter record; creation triggers automatic insert into `surat_keluar` |
| **Assignment Letter Database** | `surat_tugas_pegawai` | `id` (auto-increment), `surat_tugas_id` | *Surat Tugas* | Stores employee snapshots per assignment letter; replaced on update; linked via cascade delete on `surat_tugas(id)` |
| **Leave Decree Database** | `sk_cuti` | `id` (auto-increment) | *SK Cuti*, *Formulir Cuti* | Stores employee & supervisor snapshots, tenure, and either date-range or manual-date text; supplies both *SK Cuti* and *Formulir Cuti* PDFs |
| *(Temporary Session Store)* | *(Temporary Sessions)* | Session Identifier | Authentication | Valid for 1 hour; cleared on logout or expiration; not persisted in database tables |
