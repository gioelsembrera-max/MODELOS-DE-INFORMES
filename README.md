const $ = id => document.getElementById(id);
let htmlResultado = '';

const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const norm = s => s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/[.\s]+$/,'').replace(/\s+/g,' ').trim();

async function leerDocx(file) {
  const buf = await file.arrayBuffer();
  const r = await mammoth.extractRawText({ arrayBuffer: buf });
  return r.value;
}

function trozos(texto, max = 9000) {
  const res = []; let actual = '';
  for (const linea of texto.split('\n')) {
    if ((actual + linea).length > max) { res.push(actual); actual = ''; }
    actual += linea + '\n';
  }
  if (actual.trim()) res.push(actual);
  return res;
}

// ---------- Ortografía (LanguageTool, API pública; requiere internet) ----------
async function revisarOrtografia(texto) {
  const errores = [];
  for (const t of trozos(texto)) {
    const resp = await fetch('https://api.languagetool.org/v2/check', {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({ text: t, language: 'es' })
    });
    if (!resp.ok) throw new Error('LanguageTool respondió ' + resp.status);
    const data = await resp.json();
    for (const m of data.matches) {
      errores.push({
        contexto: m.context.text,
        ini: m.context.offset, len: m.context.length,
        mensaje: m.message,
        sugerencias: m.replacements.slice(0, 3).map(r => r.value).join(', ')
      });
    }
  }
  return errores;
}

// ---------- Incompatibilidades ----------
function analizarIncompatibilidades(informe, referencia) {
  const hallazgos = [];
  const nInforme = norm(informe);
  const lineasInf = informe.split('\n').map(l => l.trim()).filter(Boolean);

  for (const raw of referencia.split('\n')) {
    const linea = raw.trim();
    if (!linea) continue;
    let m;
    if ((m = linea.match(/^(debe incluir|obligatorio|requerido)\s*:\s*(.+)$/i))) {
      for (const t of m[2].split(';').map(x => x.trim()).filter(Boolean)) {
        const ok = nInforme.includes(norm(t));
        hallazgos.push({ tipo: ok ? 'OK' : 'FALTA', regla: linea, detalle: ok ? `Se encontró "${t}"` : `No aparece "${t}" en el informe` });
      }
    } else if ((m = linea.match(/^(no debe incluir|prohibido|evitar)\s*:\s*(.+)$/i))) {
      for (const t of m[2].split(';').map(x => x.trim()).filter(Boolean)) {
        const hay = nInforme.includes(norm(t));
        hallazgos.push({ tipo: hay ? 'INCOMPATIBLE' : 'OK', regla: linea, detalle: hay ? `El informe contiene "${t}", que está prohibido` : `No aparece "${t}"` });
      }
    } else if ((m = linea.match(/^([^:]{2,40}):\s*(.+)$/))) {
      const clave = m[1].trim(), valor = m[2].trim();
      const rx = new RegExp('^\\s*' + clave.replace(/[.*+?^${}()|[\]\\]/g, '\\$&') + '\\s*:\\s*(.+)$', 'i');
      const encontrada = lineasInf.map(l => l.match(rx)).find(Boolean);
      if (!encontrada) hallazgos.push({ tipo: 'AVISO', regla: linea, detalle: `No se encontró el dato "${clave}" en el informe` });
      else if (norm(encontrada[1]) === norm(valor)) hallazgos.push({ tipo: 'OK', regla: linea, detalle: 'Coincide' });
      else hallazgos.push({ tipo: 'INCOMPATIBLE', regla: linea, detalle: `El informe dice "${encontrada[1].trim()}" pero la referencia exige "${valor}"` });
    }
  }
  return hallazgos;
}

// ---------- Render ----------
const clase = t => t === 'OK' ? 'ok' : (t === 'AVISO' ? 'warn' : 'bad');

function renderResultado(errores, hallazgos) {
  let h = `<div class="card"><h2>Ortografía y gramática (${errores.length})</h2>`;
  if (!errores.length) h += '<p class="ok">Sin observaciones.</p>';
  else {
    h += '<table><tr><th>#</th><th>Texto</th><th>Observación</th><th>Sugerencias</th></tr>';
    errores.forEach((e, i) => {
      const ctx = esc(e.contexto.slice(0, e.ini)) + '<mark>' + esc(e.contexto.substr(e.ini, e.len)) + '</mark>' + esc(e.contexto.slice(e.ini + e.len));
      h += `<tr><td>${i + 1}</td><td>${ctx}</td><td>${esc(e.mensaje)}</td><td>${esc(e.sugerencias)}</td></tr>`;
    });
    h += '</table>';
  }
  h += '</div>';

  const malos = hallazgos.filter(x => x.tipo !== 'OK').length;
  h += `<div class="card"><h2>Incompatibilidades con el Word de referencia (${malos} de ${hallazgos.length} reglas)</h2>`;
  if (!hallazgos.length) h += '<p class="warn">No se reconocieron reglas en el archivo de referencia.</p>';
  else {
    h += '<table><tr><th>Estado</th><th>Regla</th><th>Detalle</th></tr>';
    hallazgos.forEach(x => h += `<tr><td class="${clase(x.tipo)}">${x.tipo}</td><td>${esc(x.regla)}</td><td>${esc(x.detalle)}</td></tr>`);
    h += '</table>';
  }
  return h + '</div>';
}

$('btnAnalizar').onclick = async () => {
  const fi = $('fInforme').files[0], fr = $('fRef').files[0];
  if (!fi || !fr) { $('estado').textContent = 'Sube ambos archivos .docx.'; return; }
  $('btnAnalizar').disabled = true;
  try {
    $('estado').textContent = 'Leyendo archivos…';
    const [informe, referencia] = await Promise.all([leerDocx(fi), leerDocx(fr)]);
    $('estado').textContent = 'Revisando ortografía…';
    let errores = [], aviso = '';
    try { errores = await revisarOrtografia(informe); }
    catch (e) { aviso = 'No se pudo revisar la ortografía (' + e.message + ').'; }
    const hallazgos = analizarIncompatibilidades(informe, referencia);
    const cuerpo = renderResultado(errores, hallazgos);
    $('resultado').innerHTML = cuerpo;
    htmlResultado = `<html><head><meta charset="utf-8"><style>table{border-collapse:collapse}td,th{border:1px solid #999;padding:4px}</style></head><body><h1>Resultado de revisión: ${esc(fi.name)}</h1>${cuerpo}</body></html>`;
    $('btnDescargar').style.display = 'inline-block';
    $('estado').textContent = aviso || 'Listo.';
  } catch (e) {
    $('estado').textContent = 'Error: ' + e.message;
  }
  $('btnAnalizar').disabled = false;
};

$('btnDescargar').onclick = () => {
  const blob = new Blob(['\ufeff', htmlResultado], { type: 'application/msword' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'resultado-revision.doc';
  a.click();
};
