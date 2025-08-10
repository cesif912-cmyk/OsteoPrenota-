<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Osteoprenota</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f5f5f5;
      color: #333;
      margin: 0;
      padding: 0;
      display: flex;
      justify-content: center;
    }
    .container {
      max-width: 500px;
      background: white;
      padding: 20px;
      margin-top: 20px;
      border-radius: 10px;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.1);
    }
    .logo {
      display: block;
      margin: 0 auto 10px auto;
      max-width: 80px;
    }
    h1 {
      text-align: center;
      color: #0066cc;
    }
    label {
      font-weight: bold;
      margin-top: 10px;
      display: block;
    }
    input, select, button {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
      font-size: 16px;
    }
    button {
      background-color: #0066cc;
      color: white;
      cursor: pointer;
    }
    button:hover {
      background-color: #004999;
    }
    .success, .error {
      text-align: center;
      padding: 10px;
      border-radius: 5px;
      margin-top: 10px;
    }
    .success {
      background-color: #d4edda;
      color: #155724;
    }
    .error {
      background-color: #f8d7da;
      color: #721c24;
    }
  </style>
</head>
<body>

  <div class="container">
    <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Simpleicons_Business_person.svg/1024px-Simpleicons_Business_person.svg.png" alt="Logo Osteoprenota">
    <h1>Osteoprenota</h1>

    <form id="bookingForm">
      <label>Nome</label>
      <input type="text" name="nome" required>

      <label>Cognome</label>
      <input type="text" name="cognome" required>

      <label>Email</label>
      <input type="email" name="email" required>

      <label>Cellulare</label>
      <input type="tel" name="cellulare" required>

      <label>Data</label>
      <input type="date" name="data" required>

      <label>Orario</label>
      <select name="orario" required>
        <option value="">Seleziona un orario</option>
        <option value="09:00">09:00</option>
        <option value="11:00">11:00</option>
        <option value="15:00">15:00</option>
      </select>

      <label>Servizio</label>
      <select name="servizio" id="servizio" required>
        <option value="">Seleziona un servizio</option>
        <option value="Rehab">Rehab - 70€</option>
        <option value="Fisiomassoterapia">Fisiomassoterapia - 60€</option>
        <option value="Ginnastica">Ginnastica - 50€</option>
      </select>

      <label>Acconto (30%)</label>
      <input type="text" id="acconto" name="acconto" readonly>

      <button type="submit">Prenota e paga</button>
    </form>

    <div id="message"></div>
  </div>

  <script>
    const servizioSelect = document.getElementById("servizio");
    const accontoInput = document.getElementById("acconto");

    servizioSelect.addEventListener("change", function() {
      let prezzo = 0;
      if (this.value === "Rehab") prezzo = 70;
      else if (this.value === "Fisiomassoterapia") prezzo = 60;
      else if (this.value === "Ginnastica") prezzo = 50;
      let acconto = prezzo * 0.3;
      accontoInput.value = acconto.toFixed(2) + " €";
    });

    document.getElementById("bookingForm").addEventListener("submit", function(e) {
      e.preventDefault();
      const formData = new FormData(this);

      fetch("https://script.google.com/macros/s/AKfycbz2tpFfkZpz0yssEI2e7_wnFvkGb27uaD39f0eQJTZFb8g7Jn0ExMeh9HjxHhOMAAjEXw/exec", {
        method: "POST",
        body: formData
      })
      .then(res => res.text())
      .then(data => {
        document.getElementById("message").innerHTML = `<div class='success'>Prenotazione inviata con successo!</div>`;
        this.reset();
        accontoInput.value = "";
      })
      .catch(err => {
        document.getElementById("message").innerHTML = `<div class='error'>Errore durante la prenotazione.</div>`;
      });
    });
  </script>

</body>
</html>
