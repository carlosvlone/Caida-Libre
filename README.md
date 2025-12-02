# Caida-Libre
Página sobre la Caída Libre
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Caída Libre — Comunicación Técnica Digital</title>
  <meta name="description" content="Landing page educativa y profesional sobre Caída Libre. Proyecto final: Comunicación Técnica Digital." />
  <style>
    /* Diseño limpio, profesional y responsivo (tema claro) */
    :root{--accent:#0d47a1;--muted:#556;--card:#fff;--bg:#f4f6fa}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, Arial;color:#222;background:var(--bg);}
    header{background:var(--accent);color:#fff;padding:28px 18px}
    header .container{max-width:1100px;margin:0 auto;display:flex;align-items:center;justify-content:space-between;gap:12px}
    h1{margin:0;font-size:24px}
    nav a{color:rgba(255,255,255,0.95);text-decoration:none;margin-left:14px;font-weight:600}
    .hero{max-width:1100px;margin:28px auto;padding:26px;background:var(--card);border-radius:10px;box-shadow:0 6px 18px rgba(0,0,0,0.06)}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:18px}
    @media(max-width:900px){.grid{grid-template-columns:1fr}.container{flex-direction:column;align-items:flex-start}nav a{margin-left:8px;margin-top:8px}}
    .card{background:var(--card);padding:18px;border-radius:10px;box-shadow:0 6px 18px rgba(0,0,0,0.04)}
    .lead{color:var(--muted)}
    .nav-pill{display:flex;gap:8px;flex-wrap:wrap;margin:10px 0}
    .pill{background:#eef3ff;color:var(--accent);padding:8px 10px;border-radius:999px;font-weight:600;cursor:pointer;border:1px solid rgba(13,71,161,0.08)}
    h2{color:var(--accent);margin-top:0}
    .formula{background:#eef6ff;padding:10px;border-left:4px solid var(--accent);font-family:monospace;border-radius:6px}
    .img-center{text-align:center}
    img.responsive{max-width:100%;height:auto;border-radius:8px}
    .small{font-size:14px;color:#556}
    .toc{list-style:none;padding:0;margin:10px 0}
    .toc li{margin:8px 0}
    footer{max-width:1100px;margin:22px auto;padding:12px;text-align:center;color:#444}
    /* Interactive components */
    details{background:#fbfdff;padding:10px;border-radius:6px}
    .btn{background:var(--accent);color:white;padding:10px 12px;border-radius:8px;border:none;cursor:pointer}
    .btn-ghost{background:transparent;border:1px solid rgba(13,71,161,0.12);color:var(--accent);padding:8px 10px;border-radius:8px}
    .diagram{display:flex;gap:12px;flex-wrap:wrap;align-items:center}
    .diagram .box{flex:1;min-width:220px}
    /* Reference list */
    .refs{font-size:14px}
    /* Checklist / rubric */
    .rubric{display:grid;grid-template-columns:1fr 120px;gap:12px;align-items:center}
    .meter{height:12px;background:#e9eef8;border-radius:999px;overflow:hidden}
    .meter > span{display:block;height:100%;background:var(--accent);width:0%}
    /* Quiz */
    .quiz .q{margin-bottom:12px}
    .hidden{display:none}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div>
        <h1>Caída Libre</h1>
        <div class="small">Comunicación Técnica Digital — Proyecto Final</div>
      </div>
      <nav aria-label="Navegación principal">
        <a href="#hero">Inicio</a>
        <a href="#explicacion">Explicación</a>
        <a href="#aplicacion">Aplicación</a>
        <a href="#visual">Visuales</a>
        <a href="#conclusion">Conclusión</a>
        <a href="#referencias">Referencias</a>
      </nav>
    </div>
  </header>

  <main class="hero" id="hero" role="main">
    <div class="grid">
      <section>
        <h2>Gancho — ¿Por qué debería importarme?</h2>
        <p class="lead">La <strong>caída libre</strong> es un concepto simple pero fundamental en ingeniería: describe cómo un objeto cae únicamente bajo la acción de la gravedad. Entenderlo permite diseñar sistemas de seguridad, estimar impactos y comunicar riesgos con claridad — habilidades clave para cualquier ingeniero que debe explicar sus ideas a clientes o gerentes.</p>

        <div class="card" style="margin-top:14px">
          <h3>Objetivo de esta página</h3>
          <p>Transformar un concepto académico en una explicación profesional, visual y directa: lo suficientemente profundo para ser correcto, pero lo bastante claro para que tu "jefe" lo entienda sin buscar definiciones en Google.</p>

          <div style="margin-top:10px" class="nav-pill">
            <button class="pill" data-goto="#explicacion">Ir a Explicación</button>
            <button class="pill" data-goto="#aplicacion">Ir a Aplicación</button>
            <button class="pill" data-goto="#visual">Ir a Visuales</button>
            <button class="pill" data-goto="#referencias">Ir a Referencias</button>
          </div>
        </div>

        <section id="quick-check" style="margin-top:12px">
          <h3>Chequeo rápido (¿Listo para enviar?)</h3>
          <div class="card rubric">
            <div>
              <ul class="toc">
                <li><label><input type="checkbox" class="chk" data-score="8"> Claridad y profundidad</label></li>
                <li><label><input type="checkbox" class="chk" data-score="6"> Diseño y UX</label></li>
                <li><label><input type="checkbox" class="chk" data-score="4"> Ejemplos y visuales</label></li>
                <li><label><input type="checkbox" class="chk" data-score="2"> Profesionalismo y ortografía</label></li>
              </ul>
            </div>
            <div>
              <div style="font-weight:700">Rúbrica (auto)</div>
              <div class="meter" aria-hidden="true"><span id="meterBar"></span></div>
              <div style="font-size:13px;color:#556;margin-top:6px">Puntaje proyectado: <strong id="meterScore">0</strong>/20</div>
            </div>
          </div>
          <p class="small" style="margin-top:8px">Usa esto para revisar antes de enviar. La entrega final debe funcionar en incógnito y en móvil.</p>
        </section>

      </section>

      <aside>
        <div class="card">
          <h3>Índice</h3>
          <ul class="toc">
            <li><a href="#explicacion">Explicación (teoría)</a></li>
            <li><a href="#aplicacion">Aplicación (ejemplos)</a></li>
            <li><a href="#visual">Material visual</a></li>
            <li><a href="#conclusion">Conclusión</a></li>
            <li><a href="#referencias">Referencias</a></li>
          </ul>
          <div style="margin-top:12px;display:flex;gap:8px">
            <button class="btn" id="printBtn">Generar PDF / Imprimir</button>
            <button class="btn-ghost" id="downloadBtn">Descargar HTML</button>
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <h4>Deadline</h4>
          <p class="small">Entrega: <strong>Lunes, 1 de diciembre — 23:59</strong>. Asegúrate de probar el link en incógnito y móvil.</p>
          <details>
            <summary>Consejos rápidos</summary>
            <ul>
              <li>Verifica enlaces en ventana incógnito.</li>
              <li>Evita jergas sin explicación.</li>
              <li>Incluye referencias en APA/IEEE.</li>
            </ul>
          </details>
        </div>
      </aside>
    </div>
  </main>

  <!-- Página: Explicación -->
  <section id="explicacion" class="card" style="max-width:1100px;margin:18px auto;padding:22px">
    <h2>Explicación — El núcleo</h2>
    <p class="lead">Explicación sencilla pensada para un gerente sin formación técnica. Aquí desglosamos la teoría con analogías y pasos claros.</p>

    <h3>Definición clara</h3>
    <p>Caída libre: Movimiento vertical de un objeto cuando la <strong>única fuerza</strong> que actúa sobre él es la gravedad (sin considerar resistencia del aire).</p>

    <h3>Analogía</h3>
    <p>Imagina que sueltas una pelota dentro de un tubo largo y vacío. Si el tubo está vacío de aire, la pelota cae sin fricción — eso es <em>caída libre</em>. Si hay gas o aire, la pelota encuentra resistencia y no sería caída libre perfecta.</p>

    <h3>Ecuaciones esenciales (sin sorpresas)</h3>
    <div class="formula">y(t) = h₀ - ½·g·t²</div>
    <div class="formula">v(t) = -g·t</div>
    <div class="formula">v = √(2·g·h)</div>

    <h3>Interpretación física</h3>
    <ul>
      <li>g es la aceleración: en la Tierra, ≈ 9.81 m/s².</li>
      <li>La velocidad aumenta linealmente con el tiempo.</li>
      <li>La energía potencial se convierte en energía cinética (sin pérdidas en vacío).</li>
    </ul>

    <h3>Pequeño ejercicio interactivo</h3>
    <p>Introduce una altura para obtener el tiempo y la velocidad final (sólo fórmula — no simulador).</p>
    <div style="display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-top:12px">
      <input id="hInput" type="number" placeholder="Altura (m)" min="0" style="padding:8px;border-radius:6px;border:1px solid #ddd">
      <button class="btn" id="calcBtn">Calcular</button>
      <div id="calcOut" style="font-weight:600"></div>
    </div>
  </section>

  <!-- Página: Aplicación -->
  <section id="aplicacion" class="card" style="max-width:1100px;margin:18px auto;padding:22px">
    <h2>Aplicación Real — Ejemplos y casos de uso</h2>
    <p class="lead">Cómo se usa el conocimiento de la caída libre en la industria y problemas reales que resuelve.</p>

    <h3>1. Seguridad industrial</h3>
    <p>Diseño de barreras, cálculo de energía de impacto para protecciones en plantas y para equipos que podrían caer desde alturas. Comprender la velocidad al impacto permite dimensionar amortiguadores y cascos.</p>

    <h3>2. Ingeniería civil</h3>
    <p>Estimación de tiempos de caída y velocidades para objetos que puedan desprenderse en obras, cálculo de zonas de riesgo alrededor de obras en altura.</p>

    <h3>3. Investigación y educación</h3>
    <p>Validación de experimentos de física y calibración de sensores de aceleración.</p>

    <h3>Problema resuelto (paso a paso)</h3>
    <p><strong>Situación:</strong> Un operario deja caer una pieza de 4 kg desde 12 m. ¿Con qué velocidad impacta y qué energía cinética tiene?</p>
    <ol>
      <li>Velocidad: v = √(2·g·h) = √(2·9.81·12) = 15.35 m/s</li>
      <li>Energía cinética: E = ½·m·v² = 0.5·4·15.35² = 471 J</li>
    </ol>
    <p class="small">Con esa energía se dimensionan protecciones y zonas de seguridad.</p>
  </section>

  <!-- Página: Visuales -->
  <section id="visual" class="card" style="max-width:1100px;margin:18px auto;padding:22px">
    <h2>Material de Apoyo Visual</h2>
    <p class="lead">Diagramas, videos y gráficas que aportan valor — nada de relleno.</p>

    <div class="diagram">
      <div class="box card">
        <h4>Diagrama conceptual</h4>
        <div class="img-center"><img class="responsive" src="https://upload.wikimedia.org/wikipedia/commons/thumb/0/0d/Free_fall_diagram.svg/512px-Free_fall_diagram.svg.png" alt="Diagrama de caída libre"></div>
        <p class="small">El diagrama muestra la altura inicial, la trayectoria vertical y la velocidad al impacto.</p>
      </div>

      <div class="box card">
        <h4>Video corto (incrustado)</h4>
        <p class="small">Un breve video que explica la transformación de energía en la caída.</p>
        <div style="position:relative;padding-top:56.25%">
          <!-- placeholder YouTube (reemplazar por URL real si se desea) -->
          <iframe src="https://www.youtube.com/embed/0u2x7v5d2yI" title="Video explicación caída libre" style="position:absolute;left:0;top:0;width:100%;height:100%;border:0;border-radius:8px" allowfullscreen></iframe>
        </div>
      </div>
    </div>

    <h4 style="margin-top:16px">Galería y diagramas hechos por nosotros</h4>
    <div style="display:flex;gap:12px;flex-wrap:wrap;margin-top:10px">
      <img class="responsive" src="https://i.imgur.com/2u1M7Eh.png" alt="Ilustracion 1" style="max-width:320px">
      <img class="responsive" src="https://i.imgur.com/4AiXzf8.png" alt="Ilustracion 2" style="max-width:320px">
    </div>

    <details style="margin-top:12px"><summary>Ver explicación de la gráfica energía vs tiempo</summary>
      <p class="small">A medida que el objeto cae, la energía potencial (m·g·h) disminuye y la energía cinética (½·m·v²) aumenta casi en la misma proporción en ausencia de pérdidas.</p>
    </details>

    <h4 style="margin-top:14px">Quiz: ¿Se lo explicarías a tu jefe?</h4>
    <div class="card quiz">
      <div class="q">
        <div><strong>1)</strong> ¿Qué significa "sin considerar resistencia del aire"?</div>
        <label><input type="radio" name="q1" value="a"> Que el aire no afecta el movimiento</label><br>
        <label><input type="radio" name="q1" value="b"> Que hay viento constante</label>
      </div>
      <div class="q">
        <div><strong>2)</strong> ¿Cuál es la unidad de g?</div>
        <label><input type="radio" name="q2" value="a"> m/s</label><br>
        <label><input type="radio" name="q2" value="b"> m/s²</label>
      </div>
      <button class="btn" id="checkQuiz">Revisar respuestas</button>
      <div id="quizOut" style="margin-top:10px;font-weight:700"></div>
    </div>
  </section>

  <!-- Página: Conclusión -->
  <section id="conclusion" class="card" style="max-width:1100px;margin:18px auto;padding:22px">
    <h2>Conclusión</h2>
    <p>La caída libre es un concepto que, a primera vista, parece trivial, pero es la base para muchas decisiones de ingeniería práctica: desde el diseño de elementos de seguridad hasta la comunicación clara de riesgos. Una buena presentación del concepto debe ser técnica y, al mismo tiempo, fácilmente comprensible.</p>
    <p class="small">Entrega esto como una landing profesional: una URL accesible, sin permisos extra y probada en móvil.</p>
  </section>

  <!-- Página: Referencias -->
  <section id="referencias" class="card" style="max-width:1100px;margin:18px auto;padding:22px">
    <h2>Referencias</h2>
    <p class="small">A continuación se listan fuentes y referencias en formato APA y IEEE (ejemplos):</p>
    <div class="refs">
      <p><strong>APA</strong></p>
      <ol>
        <li>Serway, R. A., & Jewett, J. W. (2018). <em>Physics for Scientists and Engineers</em> (10a ed.). Cengage Learning.</li>
        <li>Tipler, P. A., & Mosca, G. (2008). <em>Physics for Scientists and Engineers</em>. W. H. Freeman.</li>
      </ol>

      <p><strong>IEEE</strong></p>
      <ol>
        <li>R. A. Serway and J. W. Jewett, <em>Physics for Scientists and Engineers</em>, 10th ed. Cengage Learning, 2018.
        </li>
        <li>P. A. Tipler and G. Mosca, <em>Physics for Scientists and Engineers</em>. W. H. Freeman, 2008.</li>
      </ol>
    </div>

    <details style="margin-top:12px"><summary>Incluir más referencias (recomendado)</summary>
      <p class="small">Si usaste artículos, manuales o videos, añádelos aquí en APA/IEEE antes de entregar.</p>
    </details>
  </section>

  <footer>
    <div style="max-width:1100px;margin:0 auto;padding:18px">Creado para el proyecto "Comunicación Técnica Digital" — revisa que el link funcione en incógnito antes de entregar.</div>
  </footer>

  <script>
    // Navegación interna con smooth scroll
    document.querySelectorAll('[data-goto]').forEach(b=>b.addEventListener('click', e=>{ const t=document.querySelector(b.dataset.goto); if(t){ t.scrollIntoView({behavior:'smooth',block:'start'}); } }));
    document.querySelectorAll('nav a').forEach(a=>{ a.addEventListener('click', e=>{ e.preventDefault(); const id = a.getAttribute('href'); document.querySelector(id).scrollIntoView({behavior:'smooth',block:'start'}); }) });

    // Calculadora simple (ejercicio interactivo)
    const g = 9.81;
    document.getElementById('calcBtn').addEventListener('click', ()=>{
      const h = parseFloat(document.getElementById('hInput').value);
      const out = document.getElementById('calcOut');
      if (!isFinite(h) || h<0){ out.textContent='Introduce una altura válida (m).'; return; }
      const t = Math.sqrt(2*h/g);
      const v = Math.sqrt(2*g*h);
      out.textContent = `t = ${t.toFixed(3)} s · v = ${v.toFixed(3)} m/s`;
    });

    // Descarga del HTML (para entregar como respaldo)
    document.getElementById('downloadBtn').addEventListener('click', ()=>{
      const html = '<!doctype html>
' + document.documentElement.outerHTML;
      const blob = new Blob([html], {type:'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href=url; a.download='caida_libre_entrega.html'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    });

    // Imprimir / PDF
    document.getElementById('printBtn').addEventListener('click', ()=>{ window.print(); });

    // Rubric meter
    const chk = document.querySelectorAll('.chk'); const bar = document.getElementById('meterBar'); const scoreOut = document.getElementById('meterScore');
    chk.forEach(c=>c.addEventListener('change', ()=>{ let s=0; chk.forEach(x=>{ if(x.checked) s+=parseInt(x.dataset.score); }); bar.style.width = ((s/20)*100)+'%'; scoreOut.textContent = s; }));

    // Quiz checking
    document.getElementById('checkQuiz').addEventListener('click', ()=>{
      const a1 = document.querySelector('input[name=q1]:checked'); const a2 = document.querySelector('input[name=q2]:checked');
      let ok=0; let total=2; let msg='';
      if (a1 && a1.value==='a') ok++; if (a2 && a2.value==='b') ok++;
      msg = `Respuestas correctas: ${ok}/${total}.`;
      if (ok===total) msg += ' ¡Listo para explicarlo a tu jefe!';
      document.getElementById('quizOut').textContent = msg;
    });

    // Simple accessibility: focus outline for keyboard
    document.addEventListener('keydown', e=>{ if(e.key==='Tab') document.body.classList.add('show-focus'); });

    // Ensure hash links work (smooth)
    if(location.hash){ const el = document.querySelector(location.hash); if(el) setTimeout(()=>el.scrollIntoView({behavior:'smooth'}),200); }
  </script>
</body>
</html>
