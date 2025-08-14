<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Test de Compatibilidad</title>
<style>
  body { font-family: Arial, sans-serif; background: #ffe6f0; color: #333; padding: 20px; }
  h1 { text-align: center; color: #b30059; }
  form { max-width: 600px; margin: auto; background: #fff0f5; padding: 20px; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.1);}
  label { display: block; margin-top: 15px; font-weight: bold; }
  input[type="text"], textarea, select { width: 100%; padding: 8px; margin-top: 5px; border-radius: 5px; border: 1px solid #ccc; }
  button { margin-top: 20px; padding: 10px 20px; background: #b30059; color: white; border: none; border-radius: 5px; cursor: pointer; }
  button:hover { background: #e60073; }
  .admin-panel { display: none; max-width: 600px; margin: auto; background: #fff0f5; padding: 20px; border-radius: 10px; margin-top: 20px;}
  table { width: 100%; border-collapse: collapse; margin-top: 15px; }
  th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
  th { background-color: #b30059; color: white; }
</style>
</head>
<body>

<h1>Test de Compatibilidad 💖</h1>

<div id="form-container">
  <form id="compatForm">
    <label>1. Nombre:</label>
    <input type="text" name="nombre" required>

    <label>2. Grupo y semestre:</label>
    <input type="text" name="grupo" required>

    <label>3. Tu IG para cuando hagas match:</label>
    <input type="text" name="ig" required>

    <label>4. ¿Qué es lo que buscas en una relación?</label>
    <textarea name="busca" required></textarea>

    <label>5. Descríbete físicamente y cómo eres sentimentalmente:</label>
    <textarea name="descripcion" required></textarea>

    <label>6. ¿Eres extrovertidx o introvertidx?</label>
    <select name="personalidad" required>
      <option value="">Selecciona...</option>
      <option value="Extrovertidx">Extrovertidx</option>
      <option value="Introvertidx">Introvertidx</option>
    </select>

    <label>7. ¿Saldrías con…?</label>
    <select name="saldria" required>
      <option value="">Selecciona...</option>
      <option value="Solo extrovertidos">Solo extrovertidos</option>
      <option value="Solo introvertidos">Solo introvertidos</option>
      <option value="Los dos están bien">Los dos están bien</option>
    </select>

    <label>8. ¿Cuál es tu hobby?</label>
    <input type="text" name="hobby" required>

    <label>9. ¿Qué es lo que más te importa en una relación?</label>
    <select name="importa" required>
      <option value="">Selecciona...</option>
      <option value="La comunicación">La comunicación</option>
      <option value="Solo verse">Solo verse</option>
      <option value="Que sea todo mutuo">Que sea todo mutuo</option>
    </select>

    <label>10. ¿Qué prefieres?</label>
    <select name="edadPref" required>
      <option value="">Selecciona...</option>
      <option value="Mayores">Mayores</option>
      <option value="Menores">Menores</option>
      <option value="No importa">No importa</option>
    </select>

    <label>11. Para una relación la persona tiene que ser:</label>
    <select name="generoPref" required>
      <option value="">Selecciona...</option>
      <option value="Mujer">Mujer</option>
      <option value="Hombre">Hombre</option>
      <option value="No importa">No importa</option>
    </select>

    <label>12. ¿Qué tipo de música te gusta y cuál no aguantas?</label>
    <textarea name="musica" required></textarea>

    <label>13. Series o películas que te gusten:</label>
    <select name="series" required>
      <option value="">Selecciona...</option>
      <option value="Romance">Romance</option>
      <option value="Suspenso/Terror">Suspenso/Terror</option>
      <option value="Comedia">Comedia</option>
    </select>

    <button type="submit">Enviar</button>
  </form>
</div>

<div id="thankyou-message" style="display:none; text-align:center; margin-top:20px;">
  <h2>Gracias por contestarlo 🦭</h2>
  <p>Te mandaremos DM para decirte con quién hiciste match. ¡Gracias!</p>
</div>

<div class="admin-panel" id="adminPanel">
  <h2>Panel de Admin 🔒</h2>
  <table id="resultsTable">
    <thead>
      <tr>
        <th>Nombre</th><th>IG</th><th>Compatibilidad</th><th>Respuestas</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>
</div>

<script>
let responses = []; // Aquí se guardan las respuestas

// Función para calcular compatibilidad simple
function calcularCompatibilidad(r1, r2) {
  let score = 0;
  if(r1.personalidad === r2.saldria || r1.saldria === r2.personalidad) score++;
  if(r1.importa === r2.importa) score++;
  if(r1.edadPref === r2.edadPref || r1.edadPref === "No importa" || r2.edadPref === "No importa") score++;
  if(r1.generoPref === r2.generoPref || r1.generoPref === "No importa" || r2.generoPref === "No importa") score++;
  return score;
}

// Enviar formulario
document.getElementById('compatForm').addEventListener('submit', function(e){
  e.preventDefault();
  const formData = new FormData(this);
  const entry = {};
  formData.forEach((value,key)=>{ entry[key]=value });
  responses.push(entry);

  // Mostrar mensaje de agradecimiento
  document.getElementById('form-container').style.display = 'none';
  document.getElementById('thankyou-message').style.display = 'block';
});

// ADMIN: pedir contraseña para ver resultados
function showAdminPanel() {
  const pass = prompt("Ingresa la contraseña de admin:");
  if(pass === "leenanavomp") { // Contraseña actualizada
    document.getElementById('adminPanel').style.display = 'block';
    const tbody = document.querySelector("#resultsTable tbody");
    tbody.innerHTML = "";
    for(let i=0;i<responses.length;i++){
      let compatText = "";
      for(let j=0;j<responses.length;j++){
        if(i!==j){
          let score = calcularCompatibilidad(responses[i], responses[j]);
          if(score>=3) compatText += responses[j].nombre + " (Score: "+score+"), ";
        }
      }
      tbody.innerHTML += `<tr>
        <td>${responses[i].nombre}</td>
        <td>${responses[i].ig}</td>
        <td>${compatText || "Nadie aún"}</td>
        <td>${JSON.stringify(responses[i])}</td>
      </tr>`;
    }
  } else {
    alert("Contraseña incorrecta ❌");
  }
}
</script>

<p style="text-align:center; margin-top:20px;">
  <button onclick="showAdminPanel()">Ver Panel de Admin 🔒</button>
</p>

</body>
</html>
