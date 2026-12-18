# Custom Preset Icons (Animated QR)

<script src="../../jquery.min.js"></script>
<script src="../../qrcodeborder.js"></script>
<script src="../../html2canvas.min.js"></script>
<style>
  #iconapp { max-width: 980px; }
  #iconapp .row { display: flex; flex-wrap: wrap; gap: 20px; align-items: flex-start; }
  #iconapp .col { flex: 1 1 420px; min-width: 0; }
  #iconapp .tools button, #iconapp .acts button { margin: 2px 2px; padding: 4px 10px; border: 1px solid #888; border-radius: 4px; background: #f4f4f4; cursor: pointer; }
  #iconapp .tools button.on { background: #009FDF; color: #fff; border-color: #009FDF; }
  #iconapp .tools button:disabled, #iconapp .acts button:disabled { opacity: 0.4; cursor: default; }
  #iconapp #editor { width: 100%; max-width: 480px; aspect-ratio: 1; display: block; touch-action: none; background: #1b1b1b; border-radius: 6px; cursor: crosshair; user-select: none; }
  #iconapp .preview { display: flex; gap: 16px; align-items: center; margin: 10px 0; }
  #iconapp .preview div { background: #1b1b1b; border-radius: 6px; padding: 8px; line-height: 0; }
  #iconapp #shapelist { list-style: none; padding: 0; margin: 6px 0; max-height: 220px; overflow-y: auto; border: 1px solid #ccc; border-radius: 4px; }
  #iconapp #shapelist li { padding: 3px 8px; cursor: pointer; font-size: 13px; border-bottom: 1px solid #eee; }
  #iconapp #shapelist li.sel { background: #d9f1fb; }
  #iconapp #shapelist li.empty { color: #888; cursor: default; font-family: inherit; }
  #iconapp .props label { margin-right: 12px; white-space: nowrap; }
  #iconapp .hint { color: #666; font-size: 13px; }
  #iconapp .err { color: #c00; font-size: 13px; }
  #qrcode_txt { max-width: 100%; background: #fff; }
  #qrcode { background: #eee; padding: 16px; width: 360px; margin: 0 auto; }
  #qrtext { word-break: break-all; }
  #qrcode img, #qrcode canvas { max-width: 100%; height: auto; }
  #qrcode.anim > :not(#qrframe) { display: none !important; }  /* the library's own image, which it may show late */
  #qrcode:not(.anim) > #qrframe { display: none !important; }
  #animrow { margin: 8px 0; }
  #animrow label { margin-right: 12px; white-space: nowrap; }
  #animrow button { margin: 2px 2px; padding: 2px 10px; }
</style>

Replace the camera's preset icons with your own. Draw an icon below, then show the QR code to a Labs enabled camera. The new icon is saved it on the SD card.

This version splits long commands into an animated QR code: up to 9 smaller, easier to read codes shown in a loop. Hold the camera steady on the animation; it shows "QR 2/3" as parts are read, then runs the command once all the parts are in. Short commands still use a single code.

<div id="iconapp">
<div class="row">
<div class="col">
<div class="tools" id="tools">
<button data-tool="select" title="Select and move shapes (arrow keys move, Delete removes)">Select</button>
<button data-tool="R" title="Drag to draw a rectangle">Rectangle</button>
<button data-tool="Q" title="Drag to draw a rounded rectangle">Rounded</button>
<button data-tool="O" title="Drag from the centre to draw a circle">Circle</button>
<button data-tool="V" title="Drag from the centre to draw an ellipse">Ellipse</button>
<button data-tool="W" title="Drag to draw a thick line">Line</button>
<button data-tool="P" title="Click each corner; click the first point, double click or press Enter to finish">Polygon</button>
</div>
<svg id="editor" viewBox="-0.5 -0.5 25 25" xmlns="http://www.w3.org/2000/svg"></svg>
<div class="hint" id="toolhint"></div>
</div>
<div class="col">
<div class="props">
<label id="radiusrow">Corner radius <input type="range" id="radius" min="1" max="24" value="4"> <b id="radiustxt">2</b></label>
<label id="lwidthrow">Line width <input type="range" id="lwidth" min="1" max="16" value="4"> <b id="lwidthtxt">2</b></label>
<div><label><input type="checkbox" id="cutout"> Cut-out</label> <span class="hint">cuts a hole in the shape before it: the next shape you draw, or in Select, the selected shape</span></div>
<div><span class="hint">Shift while dragging: square shapes, 45&deg; lines. Select a shape and drag its handles to resize.</span></div>
</div>
<div class="acts">
<button id="undoBtn" title="Ctrl+Z">Undo</button>
<button id="dupBtn">Duplicate</button>
<button id="upBtn" title="Draw later (on top)">Forward</button>
<button id="downBtn" title="Draw earlier">Back</button>
<button id="delBtn" title="Delete key">Delete</button>
<button id="clearBtn">Clear all</button>
</div>
<ul id="shapelist"></ul>
<div class="preview">
<div id="prevBig"></div>
<div id="prevSmall"></div>
<span class="hint">Preview: 72 pixels and camera size</span> <button id="saveSvg">Download SVG</button>
</div>
</div>
</div>
</div>

<div id="ICONS_IMG">
<img src="https://gopro.github.io/labs/control/icons/icons.png" alt="ICONS_IMG"> <br>
</div>
**Icon to replace:** <select id="iconid"></select>

<div id="qrcode_txt" style="width: 410px">
  <center>
  <div style="display: flex; align-items: center; width: 408px; margin: 12px auto 0;">
    <div id="qrleft" style="flex: 1; text-align: right; padding-right: 12px; font-weight: bold; color: #005CAC; font-size: 16px; line-height: 1.2; word-break: break-word;"></div>
    <div id="qrbadge" style="box-sizing: content-box; width: 72px; height: 72px; padding: 8px; background: #009EDF; border-radius: 6px; line-height: 0;"></div>
    <div id="qrright" style="flex: 1; text-align: left; padding-left: 12px; font-weight: bold; color: #005CAC; font-size: 16px; line-height: 1.2; word-break: break-word;"><span id="qrpname"></span><div id="qrpartno"></div></div>
  </div>
  <div id="qrcode"><img id="qrframe" alt="Animated QR code" style="display: none"></div><br>
  <code id="qrtext"></code><br>
  <b><font color="#005CAC" id="qrlabel"></font></b> <small id="qrsize"></small>
  </center>
</div>
<div id="qrrender" style="display: none"></div>

<div id="animrow">
<label>Characters per code <input type="range" id="chunk" min="20" max="150" step="5" value="60"> <b id="chunktxt">60</b></label>
<label>Frame time <input type="range" id="frame" min="100" max="400" step="50" value="200"> <b id="frametxt">200</b> ms</label><br>
<span class="hint" id="qrpart"></span> <span class="err" id="qrwarn"></span>
<span id="animbtns" style="display: none"><button id="pauseBtn">Pause</button> <button id="stepBtn">Step</button></span>
</div>

<input type="checkbox" id="addpreset" name="addpreset"> <label for="addpreset">Also add a preset with this icon</label>
<span id="presetrow" style="display: none">&nbsp; Preset name: <input type="text" id="presetname" maxlength="16" size="18" value="Labs"></span><br>
<span id="pcmdrow" style="display: none">&nbsp; Preset Labs Settings (e.g. $NR01=1): <input type="text" id="presetcmd" size="43" value=""><br></span>
<span id="preamblerow" style="display: none">&nbsp; Preset Mode Type (e.g. mV, mT, mTW etc.): <input type="text" id="preamblecmd" size="20" value=""><br></span>
<span id="postamblerow" style="display: none">&nbsp; Preset Settings (e.g. r4Tp120, r1p240 etc.): <input type="text" id="postamblecmd" size="20" value=""><br></span>

<button id="copyImg">Copy Image to Clipboard</button> <button id="savePng">Save QRCode PNG</button> <button id="saveGif" style="display: none">Save QRCode GIF</button>
<br>
<br>
Share this icon as a URL: <button id="copyBtn">Copy URL to Clipboard</button> <span class="hint" id="status"></span>

**Edit an existing icon:** paste its share URL <input type="text" id="importtxt" size="40"> <button id="importBtn">Load</button> <span class="err" id="importerr"></span>

**Or load a saved QR code image:** <input type="file" id="importfile" accept=".png,.gif,image/png,image/gif"> <span class="hint">or drop a PNG or GIF saved from this page anywhere on the page</span> <span class="err" id="imgerr"></span>

**Compatibility:** Latest Labs enabled Mission series cameras only.

updated: December 18, 2026

[More features](..) for Labs enabled cameras

<script>
(function () {
  var ALPHA = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLM"; // half units 0..48
  var MAXV = 48;
  var OPS = "RQOVPW";
  var NAMES = { R: "Rectangle", Q: "Rounded rectangle", O: "Circle", V: "Ellipse", P: "Polygon", W: "Line" };
  var ICON_IDS = [0, 1, 2, 3, 4, 5, 6, 7];  // 0 is preset icon 18, the default Custom icon; "" (Auto) lets the camera pick
  var NS = "http://www.w3.org/2000/svg";

  var shapes = [];      // { op, v: [half units], cut }
  var selected = -1;
  var cutDraw = false;  // the cut-out box is ticked: new shapes are drawn as cut-outs
  var tool = "R";
  var history = [];
  var draft = null;     // shape being drawn
  var poly = null;      // polygon points being placed
  var drag = null;
  var cursor = null;
  var qrcode = null;
  var clipcopy = "";
  var lastcmd = "";
  var ready = false;    // set once the starting design is loaded
  var STORE = "labs-icon-editor";  // localStorage key: the last design, as its QR command
  var flashT = null;
  function flash(msg) {
    var s = document.getElementById("status");
    s.textContent = msg;
    clearTimeout(flashT);
    flashT = setTimeout(function () { s.textContent = ""; }, 4000);
  }

  var ed = document.getElementById("editor");

  // ---------- geometry -> SVG (same output as the camera, labs_icon_shapes_to_svg) ----------
  function num(h) {  // hundredths -> "12.5"
    var neg = h < 0, v = Math.abs(h), s = (neg ? "-" : "") + Math.floor(v / 100);
    if (v % 100) s += ("." + ("0" + (v % 100)).slice(-2)).replace(/0+$/, "");
    return s;
  }
  function c2(cmd, a, b) { return cmd + num(a * 50) + " " + num(b * 50); }
  function arc(rx, ry, large, dx, dy) { return c2("a", rx, ry) + (large ? " 0 1 1 " : " 0 0 1 ") + num(dx * 50) + " " + num(dy * 50); }
  function rnd(f) { return f < 0 ? Math.ceil(f - 0.5) : Math.floor(f + 0.5); }

  // ---------- rotation: "T<a>" before a shape turns it a * 7.5 degrees clockwise about its centre ----------
  // (the same maths as the camera, labs_icon_rotated_shape; a circle is unchanged)
  function rotCenter(s) {
    var v = s.v;
    switch (s.op) {
      case "R": case "Q": return [v[0] + v[2] / 2, v[1] + v[3] / 2];
      case "O": case "V": return [v[0], v[1]];
      case "W": return [(v[0] + v[2]) / 2, (v[1] + v[3]) / 2];
    }
    var minx = v[0], maxx = v[0], miny = v[1], maxy = v[1];
    for (var k = 2; k < v.length; k += 2) {
      minx = Math.min(minx, v[k]); maxx = Math.max(maxx, v[k]);
      miny = Math.min(miny, v[k + 1]); maxy = Math.max(maxy, v[k + 1]);
    }
    return [(minx + maxx) / 2, (miny + maxy) / 2];
  }

  function rotatedPath(s) {
    var v = s.v, c = rotCenter(s), a = s.rot * 7.5 * Math.PI / 180, cs = Math.cos(a), sn = Math.sin(a), d = "";
    function pt(x, y) {
      var dx = x - c[0], dy = y - c[1];
      return num(rnd((c[0] + dx * cs - dy * sn) * 50)) + " " + num(rnd((c[1] + dx * sn + dy * cs) * 50));
    }
    function cmd(op, x, y) { return op + pt(x, y); }
    function arc(rx, ry, large, x, y) { return "A" + num(rx * 50) + " " + num(ry * 50) + " " + num(s.rot * 750) + (large ? " 1 1 " : " 0 1 ") + pt(x, y); }
    switch (s.op) {
      case "R":
        return cmd("M", v[0], v[1]) + cmd("L", v[0] + v[2], v[1]) + cmd("L", v[0] + v[2], v[1] + v[3]) + cmd("L", v[0], v[1] + v[3]) + "z";
      case "Q": {
        var x = v[0], y = v[1], w = v[2], h = v[3], q = v[4];
        if (q * 2 > w) q = Math.floor(w / 2);
        if (q * 2 > h) q = Math.floor(h / 2);
        d = cmd("M", x + q, y) + cmd("L", x + w - q, y);
        if (q) d += arc(q, q, 0, x + w, y + q);
        d += cmd("L", x + w, y + h - q);
        if (q) d += arc(q, q, 0, x + w - q, y + h);
        d += cmd("L", x + q, y + h);
        if (q) d += arc(q, q, 0, x, y + h - q);
        d += cmd("L", x, y + q);
        if (q) d += arc(q, q, 0, x + q, y);
        return d + "z";
      }
      case "V":
        return cmd("M", v[0] - v[2], v[1]) + arc(v[2], v[3], 1, v[0] + v[2], v[1]) + arc(v[2], v[3], 1, v[0] - v[2], v[1]) + "z";
      case "P":
        d = cmd("M", v[0], v[1]);
        for (var k = 2; k < v.length; k += 2) d += cmd("L", v[k], v[k + 1]);
        return d + "z";
      case "W": {
        var x0 = c[0] + (v[0] - c[0]) * cs - (v[1] - c[1]) * sn, y0 = c[1] + (v[0] - c[0]) * sn + (v[1] - c[1]) * cs;
        var x1 = c[0] + (v[2] - c[0]) * cs - (v[3] - c[1]) * sn, y1 = c[1] + (v[2] - c[0]) * sn + (v[3] - c[1]) * cs;
        var dx = x1 - x0, dy = y1 - y0, len = Math.sqrt(dx * dx + dy * dy), half = v[4] * 0.5, px = 0, py = 0;
        if (len > 0) { px = rnd(-dy / len * half * 50); py = rnd(dx / len * half * 50); }
        var ax = rnd(x0 * 50), ay = rnd(y0 * 50), bx = rnd(x1 * 50), by = rnd(y1 * 50);
        return "M" + num(ax + px) + " " + num(ay + py) + "L" + num(bx + px) + " " + num(by + py) +
               "L" + num(bx - px) + " " + num(by - py) + "L" + num(ax - px) + " " + num(ay - py) + "z";
      }
    }
    return "";
  }

  function shapePath(s) {
    if (s.rot && s.op !== "O") return rotatedPath(s);
    var v = s.v, d = "";
    switch (s.op) {
      case "R":
        return c2("M", v[0], v[1]) + "h" + num(v[2] * 50) + "v" + num(v[3] * 50) + "h" + num(-v[2] * 50) + "z";
      case "Q": {
        var w = v[2], h = v[3], r = v[4];
        if (r * 2 > w) r = Math.floor(w / 2);
        if (r * 2 > h) r = Math.floor(h / 2);
        d = c2("M", v[0] + r, v[1]) + "h" + num((w - 2 * r) * 50);
        if (r) d += arc(r, r, 0, r, r);
        d += "v" + num((h - 2 * r) * 50);
        if (r) d += arc(r, r, 0, -r, r);
        d += "h" + num(-(w - 2 * r) * 50);
        if (r) d += arc(r, r, 0, -r, -r);
        d += "v" + num(-(h - 2 * r) * 50);
        if (r) d += arc(r, r, 0, r, -r);
        return d + "z";
      }
      case "O":
      case "V": {
        var rx = v[2], ry = s.op === "O" ? v[2] : v[3];
        return c2("M", v[0] - rx, v[1]) + arc(rx, ry, 1, 2 * rx, 0) + arc(rx, ry, 1, -2 * rx, 0) + "z";
      }
      case "P":
        d = c2("M", v[0], v[1]);
        for (var k = 2; k < v.length; k += 2) d += c2("L", v[k], v[k + 1]);
        return d + "z";
      case "W": {
        var dx = v[2] - v[0], dy = v[3] - v[1], len = Math.sqrt(dx * dx + dy * dy), half = v[4] * 0.5, px = 0, py = 0;
        if (len > 0) { px = rnd(-dy / len * half * 50); py = rnd(dx / len * half * 50); }
        return "M" + num(v[0] * 50 + px) + " " + num(v[1] * 50 + py) + "L" + num(v[2] * 50 + px) + " " + num(v[3] * 50 + py) +
               "L" + num(v[2] * 50 - px) + " " + num(v[3] * 50 - py) + "L" + num(v[0] * 50 - px) + " " + num(v[1] * 50 - py) + "z";
      }
    }
    return "";
  }

  // path elements: a cut-out shape joins the element of the shape before it (even-odd fill makes the hole)
  function elements(list) {
    var out = [];
    list.forEach(function (s, i) {
      var d = shapePath(s);
      if (s.cut && out.length) out[out.length - 1] += " " + d;
      else out.push(d);
    });
    return out;
  }

  function svgDoc(list) {
    var t = '<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24">\n';
    elements(list).forEach(function (d) { t += '<path fill="#FFFFFF" fill-rule="evenodd" d="' + d + '"/>\n'; });
    return t + "</svg>\n";
  }

  // ---------- QR text ----------
  function encode(list) {
    return list.map(function (s, i) {
      return (s.cut && i > 0 ? "X" : "") + (s.rot ? "T" + ALPHA.charAt(s.rot) : "") + s.op + s.v.map(function (c) { return ALPHA.charAt(c); }).join("");
    }).join("");
  }

  function decode(text) {  // share URL, "$ICON=\"0:...:Name\"", "0:...", ":..." (Auto) or just shapes
    var t = text.trim(), id = null, m;
    if (/^https?:\/\//i.test(t)) {
      var u = new URL(t);
      t = u.searchParams.get("cmd") || u.searchParams.get("icon") || "";
    }
    var pre = null, post = null, pi = t.search(/[$*!]M?ICON\s*=\s*["']/);
    if (pi > 0) { pre = t.slice(0, pi); t = t.slice(pi); }  // a command in front of the icon command
    var pcmd = null;
    var sp = t.match(/^([$*!]M?ICON\s*=\s*"[^"]*")(.*)$/i);  // "$ICON=..." then $PCMD="..." then a command after it
    if (sp && sp[2].trim() && !/PRES\s*=/i.test(sp[2])) {
      var rest = sp[2], pc = rest.match(/^\s*\$PCMD\s*=\s*"([^"]*)"/i);
      if (pc) { pcmd = pc[1]; rest = rest.slice(pc[0].length); }
      post = rest.trim().replace(/^!N/, "") || null;  // the !N before it is added automatically
      t = sp[1];
    }
    var cm = t.match(/\$PCMD\s*=\s*"([^"]*)"\s*$/i);
    if (cm) { pcmd = cm[1]; t = t.slice(0, cm.index).trim(); }  // a trailing $PCMD="settings"
    var pres = null, pm = t.match(/[$*!]?M?PRES\s*=\s*["']-?\d+,([^"']*)["']\s*$/i);
    if (pm) { pres = pm[1]; t = t.slice(0, pm.index).trim(); }  // a trailing $PRES="n,name"
    var perm = /^(\*|!M)ICON/i.test(t);
    m = t.match(/^[$*!]?M?ICON\s*=\s*["'](.*)["']$/i) || t.match(/^oMICON\s*=\s*["'](.*)["']$/);
    if (m) t = m[1];
    m = t.match(/^(\d{1,3})?:(.*)$/);
    if (m) {
      id = m[1] !== undefined ? parseInt(m[1], 10) : "";  // "" is Auto
      t = m[2];
      var c = t.indexOf(":");
      if (c >= 0) { pres = t.slice(c + 1); t = t.slice(0, c); }  // "...:Preset Name"
    }
    var list = [], i = 0, cut = false, rot = 0, rotSet = false;
    t = t.replace(/\s+/g, "");
    while (i < t.length) {
      var op = t.charAt(i);
      if (op === "X") {
        if (!list.length || cut) throw "unexpected X at " + (i + 1);
        cut = true; i++; continue;
      }
      if (op === "T") {  // T<a>: the next shape is turned a * 7.5 degrees
        if (rotSet || ALPHA.indexOf(t.charAt(i + 1)) < 0 || i + 1 >= t.length) throw "bad rotation (T) at " + (i + 1);
        rot = ALPHA.indexOf(t.charAt(i + 1)); rotSet = true; i += 2; continue;
      }
      if (OPS.indexOf(op) < 0) throw "unknown shape '" + op + "' at " + (i + 1);
      var start = i, v = [];
      for (i++; i < t.length && ALPHA.indexOf(t.charAt(i)) >= 0; i++) v.push(ALPHA.indexOf(t.charAt(i)));
      var n = v.length;
      if ((op === "R" && n !== 4) || (op === "Q" && n !== 5) || (op === "O" && n !== 3) || (op === "V" && n !== 4) ||
          (op === "W" && n !== 5) || (op === "P" && (n < 6 || n % 2 || n > 64)))
        throw NAMES[op] + " at " + (start + 1) + " has the wrong number of values";
      list.push({ op: op, v: v, cut: cut, rot: rot });
      cut = false; rot = 0; rotSet = false;
    }
    if (cut) throw "X at the end";
    if (rotSet) throw "T at the end";
    return { id: id, shapes: list, perm: perm, pres: pres, pcmd: pcmd, pre: pre, post: post };
  }

  // starting icon: anamorphic frame with squeeze arrows (half units)
  var DEFAULT_ICON = "R228mXQ48481Ra2BmXQa4zj1R2o8mXQ4u481RaoBmXQapzj1";
  function validId(id) { return id === "" || (id !== null && ICON_IDS.indexOf(id) >= 0); }

  // ---------- editor drawing ----------
  function el(name, attrs, parent) {
    var e = document.createElementNS(NS, name);
    for (var k in attrs) e.setAttribute(k, attrs[k]);
    if (parent) parent.appendChild(e);
    return e;
  }

  function render() {
    while (ed.firstChild) ed.removeChild(ed.firstChild);
    var grid = el("g", { stroke: "#333", "stroke-width": "0.04" }, ed);
    for (var i = 0; i <= 24; i++) {
      var col = (i % 6 === 0) ? "#4a4a4a" : "#2e2e2e";
      el("line", { x1: i, y1: 0, x2: i, y2: 24, stroke: col }, grid);
      el("line", { x1: 0, y1: i, x2: 24, y2: i, stroke: col }, grid);
    }
    el("rect", { x: 0, y: 0, width: 24, height: 24, fill: "none", stroke: "#666", "stroke-width": "0.06" }, ed);

    // the shape being drawn or moved is shown in grey on top, so it can be seen over the other shapes
    var moving = (drag && tool === "select" && drag.moved && selected >= 0) ? selected : -1;
    var still = shapes.filter(function (s, i) { return i !== moving; });
    elements(still).forEach(function (d) { el("path", { d: d, fill: "#fff", "fill-rule": "evenodd" }, ed); });
    var active = draft || (moving >= 0 ? shapes[moving] : null);
    // a cut-out being drawn or moved is much darker
    var activeCut = draft ? newCut() : (moving > 0 && !!shapes[moving].cut);
    if (active) el("path", { d: shapePath(active), fill: activeCut ? "#262626" : "#8c8c8c", "fill-opacity": activeCut ? "0.95" : "0.85", "fill-rule": "evenodd" }, ed);

    // hit areas and selection outline
    shapes.forEach(function (s, i) {
      var p = el("path", { d: shapePath(s), fill: "transparent", stroke: i === selected ? "#009FDF" : "none",
                           "stroke-width": "0.15", "stroke-dasharray": s.cut ? "0.4 0.25" : "none", "data-i": i }, ed);
      p.style.cursor = tool === "select" ? "move" : "crosshair";
    });

    if (tool === "select" && selected >= 0 && shapes[selected]) {
      var hs = shapes[selected];
      if (!hs.rot)  // resize handles are for an unrotated shape: set its rotation back to 0 to resize
        handlePoints(hs).forEach(function (h, k) {
          el("circle", { cx: h[0] / 2, cy: h[1] / 2, r: 0.4, fill: "#fff", stroke: "#009FDF", "stroke-width": "0.12", "data-h": k }, ed).style.cursor = "pointer";
        });
      if (hs.op !== "O") {  // rotate handle: a stalk from the centre, turned with the shape
        var rc = rotCenter(hs), rh = rotHandlePos(hs);
        el("line", { x1: rc[0] / 2, y1: rc[1] / 2, x2: rh[0] / 2, y2: rh[1] / 2, stroke: "#009FDF", "stroke-width": "0.08", "stroke-dasharray": "0.3 0.2" }, ed);
        el("circle", { cx: rh[0] / 2, cy: rh[1] / 2, r: 0.5, fill: "#009FDF", stroke: "#fff", "stroke-width": "0.12", "data-r": 1 }, ed).style.cursor = "grab";
      }
    }

    if (poly && poly.length) {
      var pts = poly.map(function (p) { return p[0] / 2 + "," + p[1] / 2; });
      if (cursor) pts.push(cursor[0] / 2 + "," + cursor[1] / 2);
      el("polyline", { points: pts.join(" "), fill: "rgba(0,159,223,0.25)", stroke: "#009FDF", "stroke-width": "0.12" }, ed);
      el("circle", { cx: poly[0][0] / 2, cy: poly[0][1] / 2, r: 0.45, fill: "none", stroke: "#009FDF", "stroke-width": "0.12" }, ed);
    }
    if (cursor && tool !== "select")
      el("circle", { cx: cursor[0] / 2, cy: cursor[1] / 2, r: 0.18, fill: "#009FDF" }, ed);

    renderList();
    renderPreview();
    updateButtons();
    updateQR();
  }

  function renderList() {
    var ul = document.getElementById("shapelist");
    ul.innerHTML = "";
    if (!shapes.length) {
      var li = document.createElement("li");
      li.className = "empty";
      li.textContent = "No shapes yet. Pick a tool and draw on the grid.";
      ul.appendChild(li);
      return;
    }
    shapes.forEach(function (s, i) {
      var li = document.createElement("li");
      li.className = i === selected ? "sel" : "";
      li.textContent = (i + 1) + ". " + NAMES[s.op] + (s.rot ? ", " + (s.rot * 7.5) + "\u00b0" : "") + (s.cut && i > 0 ? " (cut-out)" : "");
      li.onclick = function () { selected = i; setTool("select"); render(); };
      ul.appendChild(li);
    });
  }

  function renderPreview() {
    var doc = svgDoc(shapes);
    document.getElementById("prevBig").innerHTML = doc.replace('width="24" height="24"', 'width="72" height="72"');
    document.getElementById("prevSmall").innerHTML = doc;
    // white on blue, the same size and rounded corners as the large preview: saved with the QR code image
    document.getElementById("qrbadge").innerHTML = doc.replace('width="24" height="24"', 'width="72" height="72"');
  }

  function updateButtons() {
    var has = selected >= 0;
    document.getElementById("undoBtn").disabled = !history.length;
    document.getElementById("dupBtn").disabled = !has;
    document.getElementById("delBtn").disabled = !has;
    document.getElementById("upBtn").disabled = !has || selected >= shapes.length - 1;
    document.getElementById("downBtn").disabled = !has || selected <= 0;
    document.getElementById("clearBtn").disabled = !shapes.length;
    var cut = document.getElementById("cutout");
    // the box edits the selected shape, and sets whether the next drawn shape is a cut-out
    var drawing = tool !== "select";
    cut.disabled = has ? (selected === 0 && !(drawing && shapes.length)) : !(drawing && shapes.length);
    cut.checked = has && !drawing ? (selected > 0 && !!shapes[selected].cut) : cutDraw;

    // corner radius / line width only when drawing or editing a shape that uses them
    var sop = has ? shapes[selected].op : "";
    showSlider("radius", tool === "Q" || sop === "Q", sop === "Q" ? shapes[selected].v[4] : null);
    showSlider("lwidth", tool === "W" || sop === "W", sop === "W" ? shapes[selected].v[4] : null);
  }
  function showSlider(id, show, value) {
    document.getElementById(id + "row").style.display = show ? "" : "none";
    if (value !== null) {
      document.getElementById(id).value = value;
      document.getElementById(id + "txt").textContent = value / 2;
    }
  }

  function updateQR() {
    var id = document.getElementById("iconid").value;  // "" is Auto
    var auto = id === "";
    var addp = document.getElementById("addpreset").checked;
    document.getElementById("presetrow").style.display = addp ? "" : "none";
    document.getElementById("pcmdrow").style.display = addp ? "" : "none";
    document.getElementById("preamblerow").style.display = addp ? "" : "none";
    document.getElementById("postamblerow").style.display = addp ? "" : "none";
    var pname = presetName();
    var withPreset = addp && pname && shapes.length;
    // a preset: "GoPro Labs Preset" left of the icon, its name right of it; otherwise the caption below the QR code
    document.getElementById("qrleft").innerHTML = withPreset ? "GoPro<br>Labs<br>Preset" : "Custom<br>Preset<br>Icon";  // one word per line, right aligned
    document.getElementById("qrpname").textContent = withPreset ? pname : "";
    var cmd = '*ICON="' + id + ":" + encode(shapes) + (withPreset ? ":" + pname : "") + '"';
    if (withPreset) {
      var pcmd = presetCmd();
      var precmd = preambleCmd();
      var postcmd = postambleCmd();
      if (precmd) cmd = precmd + cmd;
      if (pcmd) cmd += '$PCMD="' + pcmd + '"';
      if (postcmd) cmd += '!N' + postcmd;
    }
    if (cmd === lastcmd) return;
    lastcmd = cmd;
    if (ready) { try { localStorage.setItem(STORE, cmd); } catch (e) { } }
    showQR(cmd);
    document.getElementById("qrtext").textContent = cmd;
    document.getElementById("qrsize").textContent = shapes.length ? "" :
      auto ? "(no shapes: the camera rejects this)" :
      "(removes custom icon " + id + ")";
    clipcopy = "https://gopro.github.io/labs/control/icons/?icon=" + encodeURIComponent(cmd);  // reopens this design for editing, like Edit an existing icon
  }

  // preset name for $PRES: up to 16 characters, no quotes or control characters
  function presetName() {
    return document.getElementById("presetname").value.replace(/["'\x00-\x1f]/g, "").trim().substring(0, 16);
  }

  // Custom Labs Settings for $PCMD: no double quotes or control characters
  function presetCmd() {
    return document.getElementById("presetcmd").value.replace(/["\x00-\x1f]/g, "").trim();
  }

  // Mode Settings: a command put in front of the icon command (no control characters)
  function preambleCmd() {
    return document.getElementById("preamblecmd").value.replace(/[\x00-\x1f]/g, "").trim();
  }
  
  // Mode Settings: a command after of the icon command (no control characters)
  function postambleCmd() {
    return document.getElementById("postamblecmd").value.replace(/[\x00-\x1f]/g, "").trim().replace(/^!N/, "");  // !N is added automatically
  }

  // ---------- animated QR: a long command split into parts "<k><N>..." shown in a loop ----------
  // Part k of N starts with the two digits k and N (13, 23, 33 for 3 parts). No Labs command starts
  // with a digit, so the camera knows these are parts. It collects them in any order and runs the
  // joined command once all N are read.
  var MAXPARTS = 9, CAMMAX = 399;  // camera limit for the joined command, in characters
  var renderer = null;  // hidden QRCode used to draw each part
  var frames = [];      // data URLs of the parts, empty for a single (static) code
  var frameIdx = 0, animT = null, paused = false;

  function frameMs() { return +document.getElementById("frame").value; }

  // split by characters (code points, never inside a UTF-8 sequence) into equal parts, so every
  // part needs the same QR version
  function splitCmd(cmd, chunk) {
    var ch = Array.from(cmd);
    if (ch.length <= chunk) return [cmd];
    var n = Math.min(MAXPARTS, Math.ceil(ch.length / chunk));
    var base = Math.floor(ch.length / n), extra = ch.length % n, out = [], p = 0;
    for (var k = 0; k < n; k++) {
      var len = base + (k < extra ? 1 : 0);
      out.push(String(k + 1) + String(n) + ch.slice(p, p + len).join(""));
      p += len;
    }
    return out;
  }

  function stopAnim() { if (animT) { clearInterval(animT); animT = null; } }
  function startAnim() {
    stopAnim();
    if (frames.length > 1 && !paused)
      animT = setInterval(function () { showFrame((frameIdx + 1) % frames.length); }, frameMs());
  }
  function showFrame(k) {
    frameIdx = k;
    document.getElementById("qrframe").src = frames[k];
    document.getElementById("qrpartno").textContent = (k + 1) + "/" + frames.length;  // under the preset name, in every captured part
    if (paused) document.getElementById("qrpart").textContent = partInfo() + " Showing part " + (k + 1) + " of " + frames.length + ".";
  }
  function partInfo() {
    var len = Array.from(lastcmd).length;
    if (frames.length <= 1) return len + " characters in one code.";
    var loop = (frames.length * frameMs() / 1000).toFixed(1);
    return frames.length + " codes of about " + Math.ceil(len / frames.length) + " characters, " + frameMs() + " ms each (" + loop + " s loop).";
  }

  function showQR(cmd) {
    var qrEl = document.getElementById("qrcode"), img = document.getElementById("qrframe");
    var parts = renderer ? splitCmd(cmd, +document.getElementById("chunk").value) : [cmd];
    var canvas = document.querySelector("#qrrender canvas");
    stopAnim();
    frames = [];
    if (parts.length > 1 && canvas) {
      frames = parts.map(function (p) { renderer.clear(); renderer.makeCode(p); return canvas.toDataURL("image/png"); });
      qrEl.classList.add("anim");
      img.style.display = "block";
      showFrame(frameIdx < frames.length ? frameIdx : 0);
      startAnim();
    } else {
      qrEl.classList.remove("anim");
      document.getElementById("qrpartno").textContent = "";
      img.style.display = "none";
      qrcode.clear();
      qrcode.makeCode(cmd);  // shows the library's own image again
    }
    var len = Array.from(cmd).length;
    document.getElementById("animbtns").style.display = frames.length > 1 ? "" : "none";
    document.getElementById("savePng").textContent = frames.length > 1 ? "Save QRCode PNG (tiled)" : "Save QRCode PNG";
    document.getElementById("saveGif").style.display = frames.length > 1 ? "" : "none";
    document.getElementById("qrpart").textContent = partInfo();
    document.getElementById("qrwarn").textContent = len > CAMMAX ? "Too long for the camera: " + len + " of " + CAMMAX + " characters." : "";
  }

  // ---------- animated GIF of the QR card ----------
  function lzw(px, out) {  // GIF LZW, 8 bit pixels
    var clear = 256, eoi = 257, size = 9, next = 258, dict = new Map();
    var acc = 0, nbits = 0, block = [];
    function emit(code) {
      acc |= code << nbits; nbits += size;
      while (nbits >= 8) {
        block.push(acc & 255); acc >>>= 8; nbits -= 8;
        if (block.length === 255) { out.push(255); Array.prototype.push.apply(out, block); block = []; }
      }
    }
    out.push(8);  // minimum code size
    emit(clear);
    var prefix = px[0];
    for (var i = 1; i < px.length; i++) {
      var k = px[i], key = prefix * 256 + k, hit = dict.get(key);
      if (hit !== undefined) { prefix = hit; continue; }
      emit(prefix);
      if (next === 4096) { emit(clear); dict.clear(); next = 258; size = 9; }
      else { if (next >= (1 << size)) size++; dict.set(key, next++); }
      prefix = k;
    }
    emit(prefix);
    emit(eoi);
    if (nbits > 0) block.push(acc & 255);
    if (block.length) { out.push(block.length); Array.prototype.push.apply(out, block); }
    out.push(0);
  }

  function gifBytes(canvases, delayMs, comment) {
    var w = canvases[0].width, h = canvases[0].height, datas = [];
    canvases.forEach(function (c) {
      if (c.width !== w || c.height !== h) {
        var t = document.createElement("canvas"); t.width = w; t.height = h;
        var tc = t.getContext("2d"); tc.fillStyle = "#fff"; tc.fillRect(0, 0, w, h); tc.drawImage(c, 0, 0); c = t;
      }
      datas.push(c.getContext("2d").getImageData(0, 0, w, h).data);
    });
    // exact palette when there are 256 colours or fewer, else a 6x7x6 colour cube (black and white stay exact)
    var map = new Map(), pal = [], exact = true, f, i, key;
    for (f = 0; f < datas.length && exact; f++) {
      var d = datas[f];
      for (i = 0; i < d.length; i += 4) {
        key = (d[i] << 16) | (d[i + 1] << 8) | d[i + 2];
        if (!map.has(key)) {
          if (pal.length === 256) { exact = false; break; }
          map.set(key, pal.length); pal.push(key);
        }
      }
    }
    if (!exact) {
      pal = [];
      for (var r = 0; r < 6; r++) for (var g = 0; g < 7; g++) for (var b = 0; b < 6; b++)
        pal.push((Math.round(r * 51) << 16) | (Math.round(g * 42.5) << 8) | Math.round(b * 51));
    }
    while (pal.length < 256) pal.push(0);

    var out = [], enc = new TextEncoder();
    function u16(v) { out.push(v & 255, (v >> 8) & 255); }
    function str(s) { for (var j = 0; j < s.length; j++) out.push(s.charCodeAt(j)); }
    str("GIF89a"); u16(w); u16(h); out.push(0xF7, 0, 0);  // global colour table of 256
    pal.forEach(function (c) { out.push((c >> 16) & 255, (c >> 8) & 255, c & 255); });
    out.push(0x21, 0xFF, 11); str("NETSCAPE2.0"); out.push(3, 1, 0, 0, 0);  // loop forever
    var cm = enc.encode(comment);  // the command, like the PNG's GoProQR text
    out.push(0x21, 0xFE);
    for (i = 0; i < cm.length; i += 255) { var part = cm.subarray(i, i + 255); out.push(part.length); Array.prototype.push.apply(out, part); }
    out.push(0);
    var delay = Math.max(2, Math.round(delayMs / 10));  // hundredths of a second
    datas.forEach(function (d) {
      out.push(0x21, 0xF9, 4, 0x04); u16(delay); out.push(0, 0);  // do not dispose, no transparency
      out.push(0x2C); u16(0); u16(0); u16(w); u16(h); out.push(0);
      var px = new Uint8Array(w * h);
      for (var p = 0, j = 0; j < d.length; j += 4, p++) {
        if (exact) px[p] = map.get((d[j] << 16) | (d[j + 1] << 8) | d[j + 2]);
        else px[p] = Math.round(d[j] / 51) * 42 + Math.round(d[j + 1] / 42.5) * 6 + Math.round(d[j + 2] / 51);
      }
      lzw(px, out);
    });
    out.push(0x3B);
    return new Uint8Array(out);
  }

  // resolves once the shown part (#qrframe) is decoded and can be drawn
  function frameReady() {
    var img = document.getElementById("qrframe");
    if (img.decode) return img.decode().catch(function () {});
    return new Promise(function (resolve) {
      if (img.complete) resolve(); else { img.onload = img.onerror = function () { resolve(); }; }
    });
  }

  // capture the QR card once per part (the animation pauses while capturing)
  function captureFrames() {
    var card = document.querySelector("#qrcode_txt"), keep = frameIdx, caps = [], k = 0;
    stopAnim();
    return new Promise(function (resolve, reject) {
      function next() {
        if (k === frames.length) { showFrame(keep); startAnim(); resolve(caps); return; }
        showFrame(k);
        // the new part's image decodes asynchronously: capture only once it is drawn, or a capture shows the part before
        frameReady().then(function () { return html2canvas(card); })
          .then(function (c) { caps.push(c); k++; next(); }, function (e) { showFrame(keep); startAnim(); reject(e); });
      }
      next();
    });
  }

  // the image for Save PNG and Copy: the card, or for an animated code every part left to right
  function cardImage() {
    if (frames.length <= 1) return html2canvas(document.querySelector("#qrcode_txt"));
    return captureFrames().then(function (caps) {
      var w = 0, h = 0;
      caps.forEach(function (c) { w += c.width; h = Math.max(h, c.height); });
      var t = document.createElement("canvas"); t.width = w; t.height = h;
      var tc = t.getContext("2d"), x = 0;
      tc.fillStyle = "#fff"; tc.fillRect(0, 0, w, h);
      caps.forEach(function (c) { tc.drawImage(c, x, 0); x += c.width; });
      return t;
    });
  }
  function canvasBlob(canvas) { return new Promise(function (resolve) { canvas.toBlob(resolve, "image/png"); }); }

  function saveGif() {
    var cmd = lastcmd, name = pngFileName().replace(/\.png$/, ".gif"), ms = frameMs();
    flash("Making the GIF...");
    captureFrames().then(function (caps) {
      var a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([gifBytes(caps, ms, "GoProQR:" + cmd)], { type: "image/gif" }));
      a.download = name;
      a.click();
      setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
      flash("GIF saved: " + caps.length + " parts, " + ms + " ms each.");
    });
  }

  // ---------- read the command back from a saved PNG (tEXt/iTXt "GoProQR") or GIF (comment "GoProQR:...") ----------
  function imageCommand(bytes) {
    var utf8 = new TextDecoder(), p, z, q;
    if (bytes.length > 8 && bytes[0] === 0x89 && bytes[1] === 0x50 && bytes[2] === 0x4E && bytes[3] === 0x47) {
      var dv = new DataView(bytes.buffer, bytes.byteOffset, bytes.byteLength);
      for (p = 8; p + 12 <= bytes.length; ) {
        var len = dv.getUint32(p), type = String.fromCharCode(bytes[p + 4], bytes[p + 5], bytes[p + 6], bytes[p + 7]);
        var data = bytes.subarray(p + 8, p + 8 + len);
        if (type === "tEXt" || type === "iTXt") {
          z = data.indexOf(0);
          if (z > 0 && utf8.decode(data.subarray(0, z)) === "GoProQR") {
            if (type === "tEXt") return new TextDecoder("latin1").decode(data.subarray(z + 1));
            if (data[z + 1] !== 0) return null;  // compressed text (never written by this page)
            q = data.indexOf(0, z + 3) + 1;      // skip the language tag
            q = data.indexOf(0, q) + 1;          // and the translated keyword
            return q > 0 ? utf8.decode(data.subarray(q)) : null;
          }
        }
        if (type === "IEND") break;
        p += 12 + len;
      }
      return null;
    }
    if (bytes.length > 13 && bytes[0] === 0x47 && bytes[1] === 0x49 && bytes[2] === 0x46) {  // GIF
      p = 13;
      if (bytes[10] & 0x80) p += 3 * (2 << (bytes[10] & 7));  // global colour table
      while (p < bytes.length) {
        var b = bytes[p];
        if (b === 0x21) {  // extension: collect its sub-blocks
          var label = bytes[p + 1], parts = [], total = 0;
          for (p += 2; p < bytes.length && bytes[p] !== 0; p += 1 + bytes[p]) {
            parts.push(bytes.subarray(p + 1, p + 1 + bytes[p]));
            total += bytes[p];
          }
          p++;
          if (label === 0xFE) {
            var all = new Uint8Array(total), o = 0;
            parts.forEach(function (c) { all.set(c, o); o += c.length; });
            var txt = utf8.decode(all);
            if (txt.indexOf("GoProQR:") === 0) return txt.slice(8);
          }
        } else if (b === 0x2C) {  // image: descriptor, local colour table, LZW data
          var ip = bytes[p + 9];
          p += 10;
          if (ip & 0x80) p += 3 * (2 << (ip & 7));
          for (p++; p < bytes.length && bytes[p] !== 0; p += 1 + bytes[p]) { }
          p++;
        } else break;  // trailer or unknown
      }
    }
    return null;
  }

  // ---------- PNG with the command in its metadata ----------
  var CRC_TABLE = null;
  function crc32(bytes) {
    if (!CRC_TABLE) {
      CRC_TABLE = [];
      for (var n = 0; n < 256; n++) {
        var c = n;
        for (var k = 0; k < 8; k++) c = (c & 1) ? (0xEDB88320 ^ (c >>> 1)) : (c >>> 1);
        CRC_TABLE[n] = c >>> 0;
      }
    }
    var crc = 0xFFFFFFFF;
    for (var i = 0; i < bytes.length; i++) crc = CRC_TABLE[(crc ^ bytes[i]) & 0xFF] ^ (crc >>> 8);
    return (crc ^ 0xFFFFFFFF) >>> 0;
  }

  // insert an uncompressed iTXt chunk (UTF-8 text) before the PNG's IEND chunk
  function pngWithText(png, keyword, text) {
    var enc = new TextEncoder();
    var kw = enc.encode(keyword), tx = enc.encode(text);
    var data = new Uint8Array(kw.length + 5 + tx.length);  // keyword\0, flag 0, method 0, no language\0, no translated keyword\0
    data.set(kw, 0);
    data.set(tx, kw.length + 5);
    var chunk = new Uint8Array(12 + data.length), dv = new DataView(chunk.buffer);
    dv.setUint32(0, data.length);
    chunk.set(enc.encode("iTXt"), 4);
    chunk.set(data, 8);
    dv.setUint32(8 + data.length, crc32(chunk.subarray(4, 8 + data.length)));
    var iend = png.length - 12;  // IEND is always the last 12 bytes
    var out = new Uint8Array(png.length + chunk.length);
    out.set(png.subarray(0, iend), 0);
    out.set(chunk, iend);
    out.set(png.subarray(iend), iend + chunk.length);
    return out;
  }

  function pngFileName() {
    var id = document.getElementById("iconid").value, pname = presetName();
    var base = (document.getElementById("addpreset").checked && pname && shapes.length) ?
      "GoProLabs-" + pname : "CustomPresetIcon-" + (id === "" ? "Auto" : id);
    // ASCII only: some browsers drop a download name with other characters (the full name stays in the metadata)
    return base.normalize("NFD").replace(/[̀-ͯ]/g, "")
               .replace(/[^A-Za-z0-9._-]+/g, "_") + ".png";
  }

  // ---------- editing ----------
  function save() {
    history.push(JSON.stringify(shapes));
    if (history.length > 100) history.shift();
  }
  function undo() {
    if (!history.length) return;
    shapes = JSON.parse(history.pop());
    if (selected >= shapes.length) selected = shapes.length - 1;
    render();
  }

  function posIdx(s) {  // indices of x,y coordinates (others are sizes)
    if (s.op === "P") return s.v.map(function (_, i) { return i; });
    if (s.op === "W") return [0, 1, 2, 3, 4, 5, 6, 7];
    return [0, 1];
  }
  function move(i, dx, dy) {
    var s = shapes[i], idx = posIdx(s), lo = -1e9, hi = 1e9, loy = -1e9, hiy = 1e9;
    idx.forEach(function (k) {
      if (k % 2 === 0) { lo = Math.max(lo, -s.v[k]); hi = Math.min(hi, MAXV - s.v[k]); }
      else { loy = Math.max(loy, -s.v[k]); hiy = Math.min(hiy, MAXV - s.v[k]); }
    });
    dx = Math.max(lo, Math.min(hi, dx));
    dy = Math.max(loy, Math.min(hiy, dy));
    idx.forEach(function (k) { s.v[k] += (k % 2 === 0) ? dx : dy; });
  }

  function clampv(x) { return Math.max(0, Math.min(MAXV, Math.round(x))); }
  function svgPoint(evt) {
    var pt = ed.createSVGPoint();
    pt.x = evt.clientX; pt.y = evt.clientY;
    var p = pt.matrixTransform(ed.getScreenCTM().inverse());
    return [clampv(p.x * 2), clampv(p.y * 2)];
  }

  // Shift: rectangles and ellipses become square, lines snap to 45 degrees
  function constrain(op, a, b, shift) {
    if (!shift) return b;
    var dx = b[0] - a[0], dy = b[1] - a[1];
    if (op === "R" || op === "Q" || op === "V") {
      var m = Math.max(Math.abs(dx), Math.abs(dy));
      return [clampv(a[0] + (dx < 0 ? -m : m)), clampv(a[1] + (dy < 0 ? -m : m))];
    }
    if (op === "W") {
      var len = Math.sqrt(dx * dx + dy * dy), ang = Math.round(Math.atan2(dy, dx) / (Math.PI / 4)) * (Math.PI / 4);
      return [clampv(a[0] + len * Math.cos(ang)), clampv(a[1] + len * Math.sin(ang))];
    }
    return b;
  }

  // the rotate handle sits beyond the shape's furthest handle point, in the direction the shape is turned (half units)
  function rotHandlePos(s) {
    var c = rotCenter(s), far = 0;
    handlePoints(s).forEach(function (h) { far = Math.max(far, Math.sqrt(Math.pow(h[0] - c[0], 2) + Math.pow(h[1] - c[1], 2))); });
    var rr = Math.max(6, far + 3), a = ((s.rot || 0) * 7.5 - 90) * Math.PI / 180;
    return [Math.max(0, Math.min(MAXV, c[0] + rr * Math.cos(a))), Math.max(0, Math.min(MAXV, c[1] + rr * Math.sin(a)))];
  }
  function svgRaw(evt) {  // pointer position in half units, not rounded
    var pt = ed.createSVGPoint();
    pt.x = evt.clientX; pt.y = evt.clientY;
    var p = pt.matrixTransform(ed.getScreenCTM().inverse());
    return [p.x * 2, p.y * 2];
  }
  function rotFromPoint(s, p, shift) {  // the rotation (0-47) that points the handle at p; Shift: 15 degree steps
    var c = rotCenter(s), ang = Math.atan2(p[1] - c[1], p[0] - c[0]) * 180 / Math.PI + 90, step = shift ? 2 : 1;
    var k = Math.round(ang / (7.5 * step)) * step;
    return ((k % 48) + 48) % 48;
  }

  // resize handles of the selected shape (half units)
  function handlePoints(s) {
    var v = s.v, o = [], i;
    switch (s.op) {
      case "R": case "Q": return [[v[0], v[1]], [v[0] + v[2], v[1]], [v[0] + v[2], v[1] + v[3]], [v[0], v[1] + v[3]]];
      case "O": return [[v[0] + v[2], v[1]]];
      case "V": return [[v[0] + v[2], v[1] + v[3]]];
      case "W": return [[v[0], v[1]], [v[2], v[3]]];
      case "P": for (i = 0; i < v.length; i += 2) o.push([v[i], v[i + 1]]); return o;
    }
    return o;
  }
  function applyHandle(s, k, p) {
    var v = s.v, old = v.join();
    switch (s.op) {
      case "R": case "Q":
        var ax = (k === 0 || k === 3) ? v[0] + v[2] : v[0], ay = (k === 0 || k === 1) ? v[1] + v[3] : v[1];
        if (p[0] === ax || p[1] === ay) return false;
        v[0] = Math.min(ax, p[0]); v[1] = Math.min(ay, p[1]); v[2] = Math.abs(p[0] - ax); v[3] = Math.abs(p[1] - ay);
        break;
      case "O":
        var r = clampv(Math.sqrt(Math.pow(p[0] - v[0], 2) + Math.pow(p[1] - v[1], 2)));
        if (!r) return false;
        v[2] = r;
        break;
      case "V":
        var rx = Math.abs(p[0] - v[0]), ry = Math.abs(p[1] - v[1]);
        if (!rx || !ry) return false;
        v[2] = rx; v[3] = ry;
        break;
      case "W":
        var ox = k === 0 ? v[2] : v[0], oy = k === 0 ? v[3] : v[1];
        if (p[0] === ox && p[1] === oy) return false;
        v[k * 2] = p[0]; v[k * 2 + 1] = p[1];
        break;
      case "P":
        v[k * 2] = p[0]; v[k * 2 + 1] = p[1];
        break;
    }
    return v.join() !== old;
  }

  function makeShape(op, a, b) {
    var dx = b[0] - a[0], dy = b[1] - a[1];
    switch (op) {
      case "R":
      case "Q": {
        var x = Math.min(a[0], b[0]), y = Math.min(a[1], b[1]), w = Math.abs(dx), h = Math.abs(dy);
        if (!w || !h) return null;
        var v = [x, y, w, h];
        if (op === "Q") v.push(+document.getElementById("radius").value);
        return { op: op, v: v, cut: false, rot: 0 };
      }
      case "O": {
        var r = clampv(Math.sqrt(dx * dx + dy * dy));
        return r ? { op: "O", v: [a[0], a[1], r], cut: false } : null;
      }
      case "V":
        return (dx && dy) ? { op: "V", v: [a[0], a[1], Math.abs(dx), Math.abs(dy)], cut: false } : null;
      case "W":
        return (dx || dy) ? { op: "W", v: [a[0], a[1], b[0], b[1], +document.getElementById("lwidth").value], cut: false } : null;
    }
    return null;
  }

  // a new shape is a cut-out when the box is ticked and there is a shape before it to cut
  function newCut() { return cutDraw && shapes.length > 0; }

  function finishPoly() {
    if (poly && poly.length >= 3) {
      save();
      var v = [];
      poly.forEach(function (p) { v.push(p[0], p[1]); });
      shapes.push({ op: "P", v: v, cut: newCut() });
      selected = shapes.length - 1;
    }
    poly = null;
    render();
  }

  ed.addEventListener("pointerdown", function (evt) {
    var p = svgPoint(evt);
    if (tool === "select") {
      var rh = evt.target.getAttribute && evt.target.getAttribute("data-r");
      if (rh !== null && rh !== undefined && selected >= 0) {
        save();
        drag = { rotate: true, moved: false };
        ed.setPointerCapture(evt.pointerId);
        return;
      }
      var hh = evt.target.getAttribute && evt.target.getAttribute("data-h");
      if (hh !== null && hh !== undefined && selected >= 0) {
        save();
        drag = { handle: +hh, moved: false };
        ed.setPointerCapture(evt.pointerId);
        return;
      }
      var hit = evt.target.getAttribute && evt.target.getAttribute("data-i");
      selected = hit !== null && hit !== undefined ? +hit : -1;
      if (selected >= 0) {
        save();
        drag = { last: p, moved: false };
        ed.setPointerCapture(evt.pointerId);
      }
      render();
      return;
    }
    if (tool === "P") {
      if (!poly) poly = [];
      var f = poly[0];
      if (poly.length >= 3 && Math.abs(f[0] - p[0]) <= 1 && Math.abs(f[1] - p[1]) <= 1) { finishPoly(); return; }
      var l = poly[poly.length - 1];
      if (!l || l[0] !== p[0] || l[1] !== p[1]) poly.push(p);
      if (poly.length >= 32) {
        document.getElementById("toolhint").textContent = "Polygon limit of 32 points reached: the shape was finished.";
        finishPoly();
        return;
      }
      render();
      return;
    }
    drag = { start: p };
    ed.setPointerCapture(evt.pointerId);
  });

  ed.addEventListener("pointermove", function (evt) {
    cursor = svgPoint(evt);
    if (drag && drag.rotate) {
      var nr = rotFromPoint(shapes[selected], svgRaw(evt), evt.shiftKey);
      if (nr !== (shapes[selected].rot || 0)) { shapes[selected].rot = nr; drag.moved = true; }
    } else if (drag && drag.handle !== undefined) {
      if (applyHandle(shapes[selected], drag.handle, cursor)) drag.moved = true;
    } else if (drag && tool === "select" && selected >= 0) {
      var dx = cursor[0] - drag.last[0], dy = cursor[1] - drag.last[1];
      if (dx || dy) { move(selected, dx, dy); drag.last = cursor; drag.moved = true; }
    } else if (drag && drag.start) {
      draft = makeShape(tool, drag.start, constrain(tool, drag.start, cursor, evt.shiftKey));
    }
    render();
  });

  ed.addEventListener("pointerup", function (evt) {
    if (drag && tool === "select") {
      if (!drag.moved) history.pop();  // a click, not a move
    } else if (drag && drag.start) {
      var s = makeShape(tool, drag.start, constrain(tool, drag.start, svgPoint(evt), evt.shiftKey));
      if (s) { save(); s.cut = newCut(); shapes.push(s); selected = shapes.length - 1; }
    }
    drag = null;
    draft = null;
    render();
  });
  ed.addEventListener("pointercancel", function () {
    if (drag && tool === "select" && !drag.moved) history.pop();
    drag = null; draft = null; render();
  });
  ed.addEventListener("pointerleave", function () { if (!drag) { cursor = null; render(); } });
  ed.addEventListener("dblclick", function () { if (tool === "P") finishPoly(); });

  document.addEventListener("keydown", function (evt) {
    var t = evt.target.tagName;
    if (t === "INPUT" || t === "SELECT" || t === "TEXTAREA") return;
    if ((evt.ctrlKey || evt.metaKey) && evt.key === "z") { undo(); evt.preventDefault(); return; }
    if (tool === "P" && poly) {
      if (evt.key === "Enter") { finishPoly(); evt.preventDefault(); }
      if (evt.key === "Escape") { poly = null; render(); }
      return;
    }
    if (selected < 0) return;
    var step = evt.shiftKey ? 2 : 1, d = { ArrowLeft: [-step, 0], ArrowRight: [step, 0], ArrowUp: [0, -step], ArrowDown: [0, step] }[evt.key];
    if (d) { save(); move(selected, d[0], d[1]); render(); evt.preventDefault(); }
    else if (evt.key === "Delete" || evt.key === "Backspace") { del(); evt.preventDefault(); }
  });

  function del() {
    if (selected < 0) return;
    save();
    shapes.splice(selected, 1);
    if (shapes.length && shapes[0].cut) shapes[0].cut = false;
    selected = Math.min(selected, shapes.length - 1);
    render();
  }

  var HINTS = {
    select: "Click a shape to select it, drag to move, drag a white dot to resize. Drag the blue dot to rotate (Shift: 15\u00b0 steps). Arrow keys move by 0.5 (Shift: 1), Delete removes it.",
    R: "Drag to draw a rectangle.", Q: "Drag to draw a rounded rectangle; set the corner radius first.",
    O: "Drag from the centre outwards.", V: "Drag from the centre to a corner of the ellipse.",
    W: "Drag from one end to the other; set the line width first.",
    P: "Click each corner. Click the first point, double click or press Enter to finish; Esc cancels."
  };
  function setTool(t) {
    if (poly && t !== "P") poly = null;
    tool = t;
    Array.prototype.forEach.call(document.querySelectorAll("#tools button"), function (b) {
      b.className = b.getAttribute("data-tool") === t ? "on" : "";
    });
    document.getElementById("toolhint").textContent = HINTS[t];
    render();
  }

  // ---------- controls ----------
  function setup() {
    Array.prototype.forEach.call(document.querySelectorAll("#tools button"), function (b) {
      b.onclick = function () { setTool(b.getAttribute("data-tool")); };
    });

    var sel = document.getElementById("iconid");
    var ao = document.createElement("option");
    ao.value = "";
    ao.textContent = "Auto";
    sel.appendChild(ao);
    ICON_IDS.forEach(function (id, i) {
      var o = document.createElement("option");
      o.value = id;
      o.textContent = "Icon " + id;
      sel.appendChild(o);
    });
    sel.onchange = render;
    document.getElementById("addpreset").onchange = render;
    document.getElementById("presetname").oninput = render;
    document.getElementById("presetcmd").oninput = render;
    document.getElementById("preamblecmd").oninput = render;
    document.getElementById("postamblecmd").oninput = render;
    function applyPreset(name, pcmd, pre, post) {
      document.getElementById("postamblecmd").value = (name !== null && post) ? post : "";
      document.getElementById("preamblecmd").value = (name !== null && pre) ? pre : "";
      document.getElementById("addpreset").checked = name !== null;
      if (name !== null) document.getElementById("presetname").value = name;
      document.getElementById("presetcmd").value = (name !== null && pcmd) ? pcmd : "";
    }

    function slider(id, apply) {
      var s = document.getElementById(id), t = document.getElementById(id + "txt");
      var pending = false;  // one undo step per slider drag, saved before the first change
      s.oninput = function () {
        t.textContent = s.value / 2;
        var sh = shapes[selected];
        if (!sh) return;
        var before = JSON.stringify(shapes);
        if (apply(sh)) {
          if (!pending) { history.push(before); if (history.length > 100) history.shift(); pending = true; }
          render();
        }
      };
      s.onchange = function () { pending = false; };
      t.textContent = s.value / 2;
    }
    slider("radius", function (sh) { if (sh.op !== "Q") return false; sh.v[4] = +document.getElementById("radius").value; return true; });
    slider("lwidth", function (sh) { if (sh.op !== "W") return false; sh.v[4] = +document.getElementById("lwidth").value; return true; });

    document.getElementById("cutout").onchange = function () {
      if (tool !== "select") cutDraw = this.checked;  // drawing: applies to the next shape
      else if (selected > 0) { save(); shapes[selected].cut = this.checked; }
      render();
    };
    document.getElementById("undoBtn").onclick = undo;
    document.getElementById("delBtn").onclick = del;
    document.getElementById("clearBtn").onclick = function () { save(); shapes = []; selected = -1; render(); };
    document.getElementById("dupBtn").onclick = function () {
      if (selected < 0) return;
      save();
      var c = JSON.parse(JSON.stringify(shapes[selected]));
      c.cut = false;
      shapes.splice(selected + 1, 0, c);
      selected++;
      var before = c.v.join();
      move(selected, 2, 2);
      if (c.v.join() === before) move(selected, -2, -2);  // at the grid edge: offset the other way
      render();
    };
    function swap(a, b) {
      save();
      var t = shapes[a]; shapes[a] = shapes[b]; shapes[b] = t;
      if (shapes[0].cut) shapes[0].cut = false;
      selected = b;
      render();
    }
    document.getElementById("upBtn").onclick = function () { if (selected >= 0 && selected < shapes.length - 1) swap(selected, selected + 1); };
    document.getElementById("downBtn").onclick = function () { if (selected > 0) swap(selected, selected - 1); };

    // load a share URL or a command (the same as opening a share URL)
    function loadText(text, err) {
      try {
        var r = decode(text);
        save();
        shapes = r.shapes;
        selected = -1;
        if (validId(r.id)) document.getElementById("iconid").value = r.id;
        applyPreset(r.pres, r.pcmd, r.pre, r.post);
        err.textContent = "";
        render();
        return true;
      } catch (e) {
        err.textContent = "Could not load: " + e;
        return false;
      }
    }
    document.getElementById("importBtn").onclick = function () {
      loadText(document.getElementById("importtxt").value, document.getElementById("importerr"));
    };

    function loadImageFile(file) {
      var err = document.getElementById("imgerr");
      file.arrayBuffer().then(function (buf) {
        var cmd = imageCommand(new Uint8Array(buf));
        if (!cmd) {
          err.textContent = file.name + ": no GoProQR data. Use a PNG or GIF saved from this page (copied images and screenshots have none).";
          return;
        }
        if (loadText(cmd, err)) flash("Loaded " + file.name + ".");
      });
    }
    document.getElementById("importfile").onchange = function () {
      if (this.files && this.files[0]) loadImageFile(this.files[0]);
      this.value = "";  // choosing the same file again still loads it
    };
    function hasFiles(e) { return e.dataTransfer && Array.prototype.indexOf.call(e.dataTransfer.types || [], "Files") >= 0; }
    document.addEventListener("dragover", function (e) { if (hasFiles(e)) { e.preventDefault(); e.dataTransfer.dropEffect = "copy"; } });
    document.addEventListener("drop", function (e) {
      if (!hasFiles(e)) return;
      e.preventDefault();  // don't let the browser open the image instead
      var f = e.dataTransfer.files[0];
      if (f) loadImageFile(f);
    });

    document.getElementById("saveSvg").onclick = function () {
      var a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([svgDoc(shapes)], { type: "image/svg+xml" }));
      var sid = document.getElementById("iconid").value;
      a.download = sid === "" ? "ICON.SVG" : "ICON" + (18 + +sid) + ".SVG";  // the camera's file name for icon n
      a.click();
      setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
    };
    document.getElementById("copyBtn").onclick = function () {
      if (!navigator.clipboard) { flash("This browser can't copy to the clipboard."); return; }
      navigator.clipboard.writeText(clipcopy).then(function () { flash("URL copied."); })
        .catch(function (e) { flash("Could not copy the URL: " + e); });
    };
    document.getElementById("saveGif").onclick = saveGif;
    document.getElementById("savePng").onclick = function () {
      var cmd = lastcmd, name = pngFileName(), n = frames.length;
      if (n > 1) name = name.replace(/\.png$/, "-tiled.png");
      cardImage().then(canvasBlob).then(function (blob) {  // the same image as Copy Image to Clipboard
        blob.arrayBuffer().then(function (buf) {
          var a = document.createElement("a");
          a.href = URL.createObjectURL(new Blob([pngWithText(new Uint8Array(buf), "GoProQR", cmd)], { type: "image/png" }));
          a.download = name;
          a.click();
          setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
        });
      });
    };
    document.getElementById("copyImg").onclick = function () {
      if (!window.ClipboardItem || !navigator.clipboard || !navigator.clipboard.write) {
        flash("This browser can't copy images here: use Save QRCode PNG instead.");
        return;
      }
      var n = frames.length;
      // the ClipboardItem is made now, inside the click, with the image to follow (needed by Safari)
      navigator.clipboard.write([new ClipboardItem({ "image/png": cardImage().then(canvasBlob) })])
        .then(function () { flash(n > 1 ? "Image of all " + n + " parts copied." : "Image copied."); })
        .catch(function (e) { flash("Could not copy the image: " + e); });
    };

    qrcode = new QRCode(document.getElementById("qrcode"), { text: '$ICON=":"', width: 360, height: 360, correctLevel: QRCode.CorrectLevel.M });
    renderer = new QRCode(document.getElementById("qrrender"), { text: '$ICON=":"', width: 360, height: 360, correctLevel: QRCode.CorrectLevel.M });
    ["chunk", "frame"].forEach(function (id) {
      document.getElementById(id).oninput = function () {
        document.getElementById(id + "txt").textContent = this.value;
        if (lastcmd) showQR(lastcmd);
      };
    });
    document.getElementById("pauseBtn").onclick = function () {
      paused = !paused;
      this.textContent = paused ? "Play" : "Pause";
      if (paused) { stopAnim(); if (frames.length > 1) showFrame(frameIdx); }
      else { document.getElementById("qrpart").textContent = partInfo(); startAnim(); }
    };
    document.getElementById("stepBtn").onclick = function () {
      if (!paused) document.getElementById("pauseBtn").onclick.call(document.getElementById("pauseBtn"));
      if (frames.length > 1) showFrame((frameIdx + 1) % frames.length);
    };

    function applyDecoded(r) {
      shapes = r.shapes;
      selected = -1;
      if (validId(r.id)) sel.value = r.id;
      applyPreset(r.pres, r.pcmd, r.pre, r.post);
    }
    // start from ?icon=0:R2cIo... (a shared design), else the last design in this browser, else the default
    var loaded = false, q = new URLSearchParams(window.location.search).get("icon");
    if (q) { try { applyDecoded(decode(q)); loaded = true; } catch (e) { } }
    if (!loaded) {
      try { var st = localStorage.getItem(STORE); if (st !== null) { applyDecoded(decode(st)); loaded = true; } } catch (e) { }
    }
    if (!loaded) shapes = decode(DEFAULT_ICON).shapes;
    ready = true;
    setTool("R");
  }

  setup();
})();
</script>
