<!doctype html>
<html lang="id">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="theme-color" content="#eff8ff">
    <meta
      name="description"
      content="Formulir pendaftaran pasien yang sederhana dan mudah digunakan."
    >
    <title>Pendaftaran Pasien — RME Care</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    >
    <style>
      :root {
        color-scheme: light;
        font-family: "Inter", sans-serif;
        color: #18334b;
        background: #f4f9fd;
        font-synthesis: none;
        text-rendering: optimizeLegibility;
        -webkit-font-smoothing: antialiased;
        --blue: #2386c8;
        --blue-dark: #176da8;
        --muted: #71869a;
        --line: #dce8f1;
      }

      * {
        box-sizing: border-box;
      }

      body {
        min-width: 320px;
        min-height: 100vh;
        margin: 0;
        background:
          radial-gradient(ellipse at 12% 8%, #e2f3ff 0, transparent 34rem),
          #f4f9fd;
      }

      button,
      input,
      textarea {
        font: inherit;
      }

      .page {
        width: min(1120px, calc(100% - 40px));
        margin: 0 auto;
        padding: 28px 0 40px;
      }

      .topbar {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 52px;
      }

      .brand {
        display: flex;
        align-items: center;
        gap: 11px;
        color: #18334b;
        font-size: 17px;
        font-weight: 700;
        letter-spacing: -0.5px;
        text-decoration: none;
      }

      .brand-mark {
        display: grid;
        width: 38px;
        height: 38px;
        place-items: center;
        border-radius: 12px;
        background: #e4f4ff;
        color: var(--blue);
      }

      .brand-mark svg {
        width: 22px;
        height: 22px;
      }

      .secure-note {
        display: flex;
        align-items: center;
        gap: 7px;
        color: var(--muted);
        font-size: 13px;
      }

      .secure-note svg {
        width: 16px;
        height: 16px;
        color: #35a77a;
      }

      main {
        display: grid;
        grid-template-columns: minmax(260px, 0.83fr) minmax(0, 1.17fr);
        align-items: center;
        gap: clamp(36px, 7vw, 90px);
      }

      .intro {
        padding-bottom: 15px;
      }

      .eyebrow {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        margin-bottom: 17px;
        color: #2583bc;
        font-size: 12px;
        font-weight: 700;
        letter-spacing: 1.25px;
        text-transform: uppercase;
      }

      .eyebrow::before {
        width: 22px;
        height: 2px;
        border-radius: 2px;
        background: #39b588;
        content: "";
      }

      h1 {
        max-width: 430px;
        margin: 0;
        color: #18334b;
        font-size: clamp(34px, 4vw, 48px);
        letter-spacing: -2px;
        line-height: 1.13;
      }

      .intro-copy {
        max-width: 390px;
        margin: 18px 0 28px;
        color: #71869a;
        font-size: 15px;
        line-height: 1.8;
      }

      .benefit {
        display: flex;
        align-items: flex-start;
        gap: 12px;
        margin-top: 18px;
      }

      .benefit-icon {
        display: grid;
        flex: 0 0 36px;
        width: 36px;
        height: 36px;
        place-items: center;
        border-radius: 11px;
        background: #e9f7f1;
        color: #31a879;
      }

      .benefit-icon svg {
        width: 18px;
        height: 18px;
      }

      .benefit strong {
        display: block;
        margin: 1px 0 4px;
        font-size: 13px;
      }

      .benefit span {
        color: var(--muted);
        font-size: 12px;
        line-height: 1.5;
      }

      .form-card {
        padding: clamp(24px, 4vw, 40px);
        border: 1px solid #e8eff5;
        border-radius: 20px;
        background: #fff;
        box-shadow: 0 18px 55px rgb(31 78 111 / 9%);
      }

      .form-heading {
        margin-bottom: 27px;
      }

      .form-heading h2 {
        margin: 0 0 7px;
        font-size: 20px;
        letter-spacing: -0.5px;
      }

      .form-heading p {
        margin: 0;
        color: var(--muted);
        font-size: 13px;
        line-height: 1.6;
      }

      .fields {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 19px 16px;
      }

      .field {
        min-width: 0;
      }

      .field.full {
        grid-column: 1 / -1;
      }

      label {
        display: block;
        margin-bottom: 8px;
        color: #354f65;
        font-size: 12px;
        font-weight: 600;
      }

      .required {
        color: #d56868;
      }

      input,
      textarea {
        display: block;
        width: 100%;
        border: 1px solid var(--line);
        border-radius: 10px;
        outline: none;
        background: #fff;
        color: #18334b;
        font-size: 13px;
        transition: border-color 150ms ease, box-shadow 150ms ease;
      }

      input {
        height: 46px;
        padding: 0 13px;
      }

      textarea {
        min-height: 94px;
        padding: 12px 13px;
        resize: vertical;
      }

      input::placeholder,
      textarea::placeholder {
        color: #a6b5c2;
      }

      input:focus,
      textarea:focus {
        border-color: #69b3e0;
        box-shadow: 0 0 0 3px rgb(53 151 209 / 12%);
      }

      input[readonly] {
        background: #f6f9fb;
        color: #536c81;
      }

      .input-with-icon {
        position: relative;
      }

      .input-with-icon input {
        padding-right: 38px;
      }

      .input-with-icon svg {
        position: absolute;
        top: 14px;
        right: 13px;
        width: 17px;
        height: 17px;
        color: #8ba0b1;
        pointer-events: none;
      }

      .hint {
        margin: 7px 0 0;
        color: #899baa;
        font-size: 11px;
      }

      .submit-button {
        display: flex;
        width: 100%;
        height: 48px;
        align-items: center;
        justify-content: center;
        gap: 9px;
        margin-top: 24px;
        border: 0;
        border-radius: 10px;
        background: var(--blue);
        color: #fff;
        cursor: pointer;
        font-size: 13px;
        font-weight: 600;
        transition: background 150ms ease, transform 150ms ease;
      }

      .submit-button:hover {
        transform: translateY(-1px);
        background: var(--blue-dark);
      }

      .submit-button:focus-visible {
        outline: 3px solid #a9d8f4;
        outline-offset: 3px;
      }

      .submit-button svg {
        width: 17px;
        height: 17px;
      }

      .form-message {
        display: none;
        margin: 15px 0 0;
        padding: 11px 13px;
        border-radius: 9px;
        background: #edf8f2;
        color: #247a56;
        font-size: 12px;
        line-height: 1.6;
      }

      .form-message.visible {
        display: block;
      }

      .privacy-note {
        margin: 15px 0 0;
        color: #8b9aa7;
        font-size: 10px;
        line-height: 1.6;
        text-align: center;
      }

      footer {
        margin-top: 44px;
        color: #9aa9b5;
        font-size: 11px;
        text-align: center;
      }

      @media (max-width: 760px) {
        .page {
          width: min(540px, calc(100% - 32px));
          padding-top: 19px;
        }

        .topbar {
          margin-bottom: 35px;
        }

        main {
          grid-template-columns: 1fr;
          gap: 26px;
        }

        .intro {
          padding-bottom: 0;
        }

        h1 {
          max-width: 480px;
          font-size: clamp(34px, 9vw, 43px);
        }

        .intro-copy {
          margin: 13px 0 18px;
          font-size: 14px;
        }

        .benefit {
          display: none;
        }

        .form-card {
          padding: 24px 20px;
        }

        footer {
          margin-top: 28px;
        }
      }

      @media (max-width: 420px) {
        .secure-note {
          font-size: 11px;
        }

        .fields {
          grid-template-columns: 1fr;
          gap: 16px;
        }

        .field.full {
          grid-column: auto;
        }
      }
    </style>
  </head>
  <body>
    <div class="page">
      <header class="topbar">
        <a class="brand" href="#" aria-label="RME Care, beranda">
          <span class="brand-mark" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none">
              <path d="M12 20s-7-4.35-7-10a4 4 0 0 1 7-2.65A4 4 0 0 1 19 10c0 5.65-7 10-7 10Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
              <path d="M8.5 12h2l1.1-2.2 1.6 4.4 1.2-2.2h1.1" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </span>
          RME Care
        </a>
        <div class="secure-note">
          <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M12 3 5 6v5c0 4.5 2.9 8 7 10 4.1-2 7-5.5 7-10V6l-7-3Z" stroke="currentColor" stroke-width="1.7" stroke-linejoin="round"/>
            <path d="m9 12 2 2 4-4" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          Pendaftaran pasien
        </div>
      </header>

      <main>
        <section class="intro" aria-labelledby="page-title">
          <div class="eyebrow">Layanan kesehatan</div>
          <h1 id="page-title">Mulai dengan data yang tepat.</h1>
          <p class="intro-copy">
            Lengkapi formulir pendaftaran pasien untuk membantu kami memberikan
            pelayanan yang lebih baik untuk Anda.
          </p>
          <div class="benefit">
            <span class="benefit-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none">
                <path d="m5 12 4 4L19 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </span>
            <div>
              <strong>Proses mudah dan cepat</strong>
              <span>Isi data diri Anda dalam beberapa langkah sederhana.</span>
            </div>
          </div>
          <div class="benefit">
            <span class="benefit-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none">
                <path d="M12 3 5 6v5c0 4.5 2.9 8 7 10 4.1-2 7-5.5 7-10V6l-7-3Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
                <path d="m9 12 2 2 4-4" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </span>
            <div>
              <strong>Data terisi dengan jelas</strong>
              <span>Umur dihitung otomatis berdasarkan tanggal lahir.</span>
            </div>
          </div>
        </section>

        <section class="form-card" aria-labelledby="form-title">
          <div class="form-heading">
            <h2 id="form-title">Data pasien</h2>
            <p>Masukkan informasi sesuai identitas resmi Anda.</p>
          </div>
          <form id="patient-form">
            <div class="fields">
              <div class="field full">
                <label for="patient-name">Nama pasien <span class="required">*</span></label>
                <input
                  id="patient-name"
                  name="namaPasien"
                  type="text"
                  placeholder="Contoh: Budi Santoso"
                  autocomplete="name"
                  required
                >
              </div>

              <div class="field full">
                <label for="nik">NIK <span class="required">*</span></label>
                <input
                  id="nik"
                  name="nik"
                  type="text"
                  inputmode="numeric"
                  placeholder="16 digit NIK"
                  minlength="16"
                  maxlength="16"
                  pattern="[0-9]{16}"
                  autocomplete="off"
                  aria-describedby="nik-hint"
                  required
                >
                <p class="hint" id="nik-hint">Masukkan 16 digit nomor induk kependudukan.</p>
              </div>

              <div class="field">
                <label for="birth-date">Tanggal lahir <span class="required">*</span></label>
                <div class="input-with-icon">
                  <input
                    id="birth-date"
                    name="tanggalLahir"
                    type="date"
                    autocomplete="bday"
                    required
                  >
                  <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                    <rect x="3.5" y="5" width="17" height="15.5" rx="2" stroke="currentColor" stroke-width="1.6"/>
                    <path d="M7.5 3.5v3M16.5 3.5v3M3.5 9.5h17" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/>
                  </svg>
                </div>
              </div>

              <div class="field">
                <label for="age">Umur</label>
                <input id="age" name="umur" type="text" placeholder="Otomatis" readonly>
              </div>

              <div class="field full">
                <label for="address">Alamat <span class="required">*</span></label>
                <textarea
                  id="address"
                  name="alamat"
                  placeholder="Nama jalan, nomor rumah, kelurahan, kecamatan"
                  autocomplete="street-address"
                  required
                ></textarea>
              </div>
            </div>

            <button class="submit-button" type="submit">
              Daftar sebagai pasien
              <svg viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
            <p class="form-message" id="form-message" role="status" aria-live="polite"></p>
            <p class="privacy-note">
              Data pada halaman demo ini tidak dikirim atau disimpan ke server.
            </p>
          </form>
        </section>
      </main>
      <footer>© 2026 RME Care · Pendaftaran pasien</footer>
    </div>

    <script>
      const birthDateInput = document.querySelector("#birth-date");
      const ageInput = document.querySelector("#age");
      const patientForm = document.querySelector("#patient-form");
      const formMessage = document.querySelector("#form-message");

      function updateAge() {
        if (!birthDateInput.value) {
          ageInput.value = "";
          return;
        }

        const [year, month, day] = birthDateInput.value.split("-").map(Number);
        const today = new Date();
        let age = today.getFullYear() - year;
        const birthdayHasPassed =
          today.getMonth() + 1 > month ||
          (today.getMonth() + 1 === month && today.getDate() >= day);

        if (!birthdayHasPassed) age -= 1;
        ageInput.value = age >= 0 ? `${age} tahun` : "";
      }

      const today = new Date();
      birthDateInput.max = [
        today.getFullYear(),
        String(today.getMonth() + 1).padStart(2, "0"),
        String(today.getDate()).padStart(2, "0"),
      ].join("-");
      birthDateInput.addEventListener("input", updateAge);
      birthDateInput.addEventListener("change", updateAge);

      patientForm.addEventListener("submit", (event) => {
        event.preventDefault();
        updateAge();
        formMessage.textContent =
          "Formulir berhasil divalidasi. Ini halaman demo; data belum dikirim atau disimpan.";
        formMessage.classList.add("visible");
      });
    </script>
  </body>
</html>
