Welcome to the Keraru-school-cluster- wiki!
<!DOCTYPE html>
<html lang="om">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Login - Keraru School Cluster</title>

  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: Arial, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      background: linear-gradient(135deg, #073b66, #1683b8);
    }

    .login-box {
      width: 100%;
      max-width: 430px;
      background: white;
      padding: 30px;
      border-radius: 18px;
      box-shadow: 0 15px 40px rgba(0,0,0,.25);
    }

    .logo {
      width: 80px;
      height: 80px;
      margin: 0 auto 15px;
      border-radius: 50%;
      background: #073b66;
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 34px;
      font-weight: bold;
    }

    h1 {
      text-align: center;
      color: #073b66;
      font-size: 25px;
      margin-bottom: 8px;
    }

    .subtitle {
      text-align: center;
      color: #666;
      line-height: 1.5;
      margin-bottom: 25px;
    }

    label {
      display: block;
      font-weight: bold;
      margin-bottom: 7px;
      color: #333;
    }

    input {
      width: 100%;
      padding: 13px;
      border: 1px solid #ccd5df;
      border-radius: 9px;
      font-size: 15px;
      outline: none;
      margin-bottom: 17px;
    }

    input:focus {
      border-color: #1683b8;
    }

    button {
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 9px;
      background: #073b66;
      color: white;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: #1683b8;
    }

    button:disabled {
      background: #999;
      cursor: not-allowed;
    }

    .forgot {
      display: block;
      text-align: right;
      color: #1683b8;
      font-size: 14px;
      margin-top: -7px;
      margin-bottom: 15px;
      cursor: pointer;
    }

    .message {
      display: none;
      padding: 12px;
      border-radius: 8px;
      margin-bottom: 18px;
      text-align: center;
      font-weight: bold;
      line-height: 1.5;
    }

    .success {
      display: block;
      background: #e4f7ec;
      color: #08783e;
    }

    .error {
      display: block;
      background: #ffe5e5;
      color: #b00020;
    }

    .footer {
      text-align: center;
      color: #777;
      font-size: 13px;
      line-height: 1.6;
      margin-top: 25px;
    }

    @media(max-width: 500px) {
      .login-box {
        padding: 22px;
      }

      h1 {
        font-size: 22px;
      }
    }
  </style>
</head>

<body>

<div class="login-box">

  <div class="logo">K</div>

  <h1>Keraru School Cluster</h1>

  <p class="subtitle">
    Sirna Hordoffii fi To'annoo<br>
    Manneen Barnootaa
  </p>

  <div id="message" class="message"></div>

  <form id="loginForm">

    <label for="email">
      Email
    </label>

    <input
      type="email"
      id="email"
      placeholder="Email galchi"
      autocomplete="email"
      required
    >

    <label for="password">
      Password
    </label>

    <input
      type="password"
      id="password"
      placeholder="Password galchi"
      autocomplete="current-password"
      required
    >

    <span
      class="forgot"
      id="forgotPassword"
    >
      Password irraanfattee?
    </span>

    <button
      type="submit"
      id="loginButton"
    >
      🔐 Seeni
    </button>

  </form>

  <div class="footer">
    Godina Harargee Lixaa — Aanaa Doobbaa<br>
    Keraru / Qaraaruu School Cluster
  </div>

</div>


<script>

/* =========================================
   SUPABASE CONFIGURATION
========================================= */

const SUPABASE_URL =
  "https://blwpuiannyditjsaghdn.supabase.co";

const SUPABASE_KEY =
  "sb_publishable_hJanJxqPXpTnFv-GTtjNWg_ITFJe-D7";

const supabaseClient =
  window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_KEY
  );


/* =========================================
   ELEMENTS
========================================= */

const loginForm =
  document.getElementById("loginForm");

const loginButton =
  document.getElementById("loginButton");

const forgotPassword =
  document.getElementById("forgotPassword");

const message =
  document.getElementById("message");


/* =========================================
   MESSAGE
========================================= */

function showMessage(text, type) {

  message.textContent = text;

  message.className =
    "message " + type;

}


/* =========================================
   CHECK EXISTING SESSION
========================================= */

async function checkSession() {

  const {
    data: {
      session
    }
  } = await supabaseClient.auth.getSession();

  if (session) {

    window.location.href =
      "dashboard.html";

  }

}

checkSession();


/* =========================================
   LOGIN
========================================= */

loginForm.addEventListener(
  "submit",
  async function(event) {

    event.preventDefault();

    const email =
      document.getElementById("email")
        .value
        .trim();

    const password =
      document.getElementById("password")
        .value;


    loginButton.disabled = true;

    loginButton.textContent =
      "⏳ Seenaa jira...";


    const {
      data,
      error
    } =
      await supabaseClient.auth.signInWithPassword({
        email: email,
        password: password
      });


    if (error) {

      showMessage(
        "❌ Email ykn Password sirrii miti.",
        "error"
      );

      loginButton.disabled = false;

      loginButton.textContent =
        "🔐 Seeni";

      return;
    }


    if (data.session) {

      showMessage(
        "✅ Milkaa'eera! Dashboarditti ce'aa...",
        "success"
      );

      setTimeout(function() {

        window.location.href =
          "dashboard.html";

      }, 700);

    }

  }
);


/* =========================================
   PASSWORD RESET
========================================= */

forgotPassword.addEventListener(
  "click",
  async function() {

    const email =
      document.getElementById("email")
        .value
        .trim();


    if (!email) {

      showMessage(
        "Jalqaba Email keessan galchaa.",
        "error"
      );

      return;
    }


    const {
      error
    } =
      await supabaseClient.auth
        .resetPasswordForEmail(
          email,
          {
            redirectTo:
              window.location.origin +
              "/password.html"
          }
        );


    if (error) {

      showMessage(
        "❌ Password reset hin milkoofne.",
        "error"
      );

      return;
    }


    showMessage(
      "✅ Link Password haaromsuu email keessanitti ergameera.",
      "success"
    );

  }
);


/* =========================================
   AUTH STATE
========================================= */

supabaseClient.auth.onAuthStateChange(
  function(event, session) {

    if (
      event === "SIGNED_IN" &&
      session
    ) {

      window.location.href =
        "dashboard.html";

    }

  }
);

</script>

</body>
</html>