<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Script Flux C — Après Optin · Réparateur du Peuple</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Manrope:wght@300;400;500;600;700;800&display=swap');

*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;}

:root {
  --white:   #FFFFFF;
  --off:     #F7F9FC;
  --ice:     #EEF4FF;
  --blue-l:  #C7D9FF;
  --blue:    #3B6EF5;
  --navy:    #0D1B3E;
  --mid:     #8A96B0;
  --border:  #E4EBF8;
  --success: #34C77B;
  --warn:    #F59E0B;
  --red:     #EF4444;
  --purple:  #8B5CF6;
  --wa:      #25D366;
  --wa-d:    #128C7E;
  --wa-bg:   #ECE5DD;
  --wa-us:   #DCF8C6;
}

body { background: #F0F4FB; font-family: 'Manrope', sans-serif; color: var(--navy); }

/* HEADER */
header {
  background: var(--navy); padding: 16px 40px;
  display: flex; align-items: center; justify-content: space-between;
  position: sticky; top: 0; z-index: 100;
}
.h-left h1 { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 16px; font-weight: 800; color: white; }
.h-left p { font-size: 11px; color: var(--mid); margin-top: 2px; }
.h-pills { display: flex; gap: 8px; }
.hpill { padding: 4px 12px; border-radius: 20px; font-size: 10px; font-weight: 700; }
.hp-wa  { background: rgba(37,211,102,0.2); color: #4ade80; border: 1px solid rgba(37,211,102,0.3); }
.hp-b   { background: rgba(59,110,245,0.25); color: #7aaeff; border: 1px solid rgba(59,110,245,0.3); }
.hp-o   { background: rgba(249,115,22,0.2); color: #fdba74; border: 1px solid rgba(249,115,22,0.3); }
.hp-p   { background: rgba(139,92,246,0.2); color: #c4b5fd; border: 1px solid rgba(139,92,246,0.3); }

.wrap { max-width: 900px; margin: 0 auto; padding: 32px 24px 80px; }

/* SDIV */
.sdiv {
  display: flex; align-items: center; gap: 12px;
  margin: 36px 0 18px;
  font-size: 10px; font-weight: 800; letter-spacing: 2.5px;
  text-transform: uppercase; color: var(--mid);
}
.sdiv::before,.sdiv::after { content:''; flex:1; height:1px; background:var(--border); }

/* INTRO */
.intro-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 10px; margin-bottom: 24px; }
.ig { background: white; border: 1.5px solid var(--border); border-radius: 12px; padding: 14px 16px; }
.ig-l { font-size: 9px; font-weight: 800; letter-spacing: 2px; text-transform: uppercase; color: var(--mid); margin-bottom: 4px; }
.ig-v { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; font-weight: 700; color: var(--navy); }

/* FLOW */
.flow {
  background: white; border: 1.5px solid var(--border);
  border-radius: 14px; padding: 20px 24px; margin-bottom: 28px;
}
.flow h3 { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; font-weight: 800; color: var(--navy); margin-bottom: 16px; }
.flow-main { display: flex; align-items: center; gap: 0; flex-wrap: wrap; row-gap: 8px; }
.fstep {
  display: flex; flex-direction: column; align-items: center; gap: 4px;
  padding: 10px 12px; border-radius: 10px; font-size: 11px; font-weight: 700;
  text-align: center; min-width: 80px; border: 1.5px solid;
}
.fs-wa   { background: rgba(37,211,102,0.08); color: var(--wa-d); border-color: rgba(37,211,102,0.3); }
.fs-blue { background: var(--ice); color: var(--blue); border-color: var(--blue-l); }
.fs-green{ background: rgba(52,199,123,0.08); color: var(--success); border-color: rgba(52,199,123,0.3); }
.fs-warn { background: rgba(245,158,11,0.08); color: var(--warn); border-color: rgba(245,158,11,0.25); }
.fs-purple{background:rgba(139,92,246,0.08); color: var(--purple); border-color: rgba(139,92,246,0.25); }
.fs-navy { background: rgba(13,27,62,0.06); color: var(--navy); border-color: rgba(13,27,62,0.15); }
.farr { font-size: 14px; color: var(--mid); padding: 0 4px; }
.fstep .fi { font-size: 18px; }
.flow-branch {
  margin-top: 12px; padding-top: 12px;
  border-top: 1px dashed var(--border);
  display: flex; align-items: center; gap: 0; flex-wrap: wrap; row-gap: 8px;
}
.branch-label { font-size: 10px; color: var(--mid); font-weight: 600; white-space: nowrap; padding: 0 6px; }

/* ── WA PHONE MOCKUP ── */
.phone-wrap {
  background: white; border: 1.5px solid var(--border);
  border-radius: 14px; overflow: hidden; margin-bottom: 12px;
}
.phone-header {
  padding: 12px 18px; border-bottom: 1.5px solid var(--border);
  display: flex; align-items: center; gap: 12px;
}
.ph-step {
  width: 28px; height: 28px; border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  font-family: 'Plus Jakarta Sans', sans-serif; font-size: 12px; font-weight: 800;
}
.ps-wa    { background: rgba(37,211,102,0.12); color: var(--wa-d); }
.ps-green { background: rgba(52,199,123,0.1); color: var(--success); }
.ps-warn  { background: rgba(245,158,11,0.1); color: var(--warn); }
.ps-blue  { background: var(--ice); color: var(--blue); }
.ps-purple{ background: rgba(139,92,246,0.1); color: var(--purple); }
.ps-red   { background: rgba(239,68,68,0.1); color: var(--red); }
.ps-navy  { background: rgba(13,27,62,0.08); color: var(--navy); }

.ph-title { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 14px; font-weight: 800; color: var(--navy); }
.ph-sub { font-size: 11px; color: var(--mid); margin-top: 1px; }
.ph-tag {
  margin-left: auto; font-size: 9px; font-weight: 800; letter-spacing: 1px; text-transform: uppercase;
  padding: 3px 10px; border-radius: 5px;
}
.pt-wa     { background: rgba(37,211,102,0.12); color: var(--wa-d); }
.pt-call   { background: rgba(249,115,22,0.1); color: #c2410c; }
.pt-email  { background: var(--ice); color: var(--blue); }
.pt-close  { background: rgba(52,199,123,0.1); color: var(--success); }
.pt-down   { background: rgba(245,158,11,0.1); color: var(--warn); }

/* WA chat area */
.wa-chat {
  background: var(--wa-bg);
  background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c8c3bb' fill-opacity='0.15'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  padding: 16px 14px; display: flex; flex-direction: column; gap: 10px;
}

.wa-date {
  text-align: center; font-size: 10px; font-weight: 600;
  color: #888; background: rgba(255,255,255,0.7);
  padding: 3px 12px; border-radius: 10px; align-self: center;
}

.wa-msg { display: flex; flex-direction: column; max-width: 78%; }

.wa-msg.us { align-self: flex-end; }
.wa-msg.them { align-self: flex-start; }

.wa-bubble {
  padding: 9px 14px; border-radius: 12px;
  font-size: 13px; line-height: 1.7; position: relative;
}

.wa-bubble.us {
  background: var(--wa-us); color: #1a1a1a;
  border-radius: 12px 12px 2px 12px;
}

.wa-bubble.them {
  background: white; color: #1a1a1a;
  border-radius: 12px 12px 12px 2px;
  box-shadow: 0 1px 2px rgba(0,0,0,0.08);
}

.wa-bubble strong { font-weight: 700; }
.wa-bubble em { font-style: normal; color: var(--wa-d); font-weight: 600; }

.wa-time {
  font-size: 10px; color: #888; margin-top: 3px;
  text-align: right;
}
.wa-msg.them .wa-time { text-align: left; }

.wa-sender {
  font-size: 10px; font-weight: 800; color: var(--wa-d);
  margin-bottom: 3px; padding-left: 2px;
}

/* Phone body notes */
.phone-body { padding: 16px 20px; display: flex; flex-direction: column; gap: 12px; }

/* NOTE / WARN / SUCCESS BLOCKS */
.note {
  background: var(--ice); border: 1px solid var(--blue-l);
  border-radius: 10px; padding: 11px 15px;
  font-size: 11.5px; color: #2a3a6b; line-height: 1.6;
}
.note strong { font-weight: 700; }

.warn-note {
  background: rgba(245,158,11,0.06);
  border-left: 3px solid var(--warn);
  border-radius: 0 10px 10px 0; padding: 11px 15px;
  font-size: 11.5px; color: #7a5000; line-height: 1.6;
}
.warn-note strong { font-weight: 700; }

.success-note {
  background: rgba(52,199,123,0.06); border: 1px solid rgba(52,199,123,0.25);
  border-radius: 10px; padding: 11px 15px;
  font-size: 11.5px; color: #1a6640; line-height: 1.6;
}
.success-note strong { font-weight: 700; }

/* ROUTE CARDS */
.routes { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; margin: 4px 0 16px; }
.rc { border-radius: 12px; padding: 14px 16px; border: 1.5px solid; }
.rc-g { background: rgba(52,199,123,0.06); border-color: rgba(52,199,123,0.3); }
.rc-o { background: rgba(249,115,22,0.06); border-color: rgba(249,115,22,0.25); }
.rc-w { background: rgba(245,158,11,0.06); border-color: rgba(245,158,11,0.25); }
.rc-title { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 12px; font-weight: 800; margin-bottom: 6px; }
.rc-g .rc-title { color: var(--success); }
.rc-o .rc-title { color: #c2410c; }
.rc-w .rc-title { color: var(--warn); }
.rc-body { font-size: 11.5px; line-height: 1.6; color: #3a4a6b; }
.rc-body strong { font-weight: 700; color: var(--navy); }

/* CALL SCRIPT */
.call-step {
  background: white; border: 1.5px solid var(--border);
  border-radius: 12px; overflow: hidden; margin-bottom: 10px;
}
.call-step-head {
  padding: 11px 16px; border-bottom: 1.5px solid var(--border);
  display: flex; align-items: center; gap: 10px;
  background: rgba(249,115,22,0.04);
}
.cs-num {
  width: 26px; height: 26px; border-radius: 7px;
  background: rgba(249,115,22,0.12); color: #c2410c;
  display: flex; align-items: center; justify-content: center;
  font-family: 'Plus Jakarta Sans', sans-serif; font-size: 12px; font-weight: 800;
}
.cs-title { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; font-weight: 800; color: var(--navy); }
.cs-dur { margin-left: auto; font-size: 10px; font-weight: 700; color: var(--mid); background: var(--off); padding: 2px 8px; border-radius: 4px; }
.call-step-body { padding: 14px 16px; }
.call-line {
  font-size: 13.5px; line-height: 1.8; color: #3a4a6b;
  padding: 10px 14px; background: var(--off); border-radius: 8px; margin-bottom: 8px;
  border-left: 3px solid transparent;
}
.call-line:last-child { margin-bottom: 0; }
.call-line.speaker { border-left-color: #c2410c; }
.call-line strong { color: var(--navy); font-weight: 700; }
.call-line em { color: #c2410c; font-style: normal; font-weight: 600; }
.call-cue {
  font-size: 10px; color: var(--mid); background: white;
  border: 1px solid var(--border); border-radius: 6px;
  padding: 5px 10px; display: inline-block; margin-top: 4px;
}

/* OBJECTIONS */
.obj-grid { display: flex; flex-direction: column; gap: 10px; }
.obj { background: white; border: 1.5px solid var(--border); border-radius: 12px; overflow: hidden; }
.obj-head { padding: 11px 16px; border-bottom: 1.5px solid var(--border); display: flex; align-items: center; gap: 10px; }
.obj-icon { font-size: 18px; }
.obj-title { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; font-weight: 800; color: var(--navy); }
.obj-cols { display: grid; grid-template-columns: 1fr 1fr; }
.obj-col { padding: 13px 16px; }
.obj-col:first-child { border-right: 1.5px solid var(--border); }
.obj-col-lbl { font-size: 9px; font-weight: 800; letter-spacing: 1.5px; text-transform: uppercase; color: var(--mid); margin-bottom: 8px; }
.obj-text { font-size: 12.5px; line-height: 1.7; color: #3a4a6b; }
.obj-text strong { color: var(--navy); font-weight: 700; }

/* EMAIL CARDS */
.email-card {
  background: white; border: 1.5px solid var(--border);
  border-radius: 14px; overflow: hidden; margin-bottom: 10px;
}
.email-header {
  padding: 12px 18px; border-bottom: 1.5px solid var(--border);
  display: flex; align-items: center; gap: 12px;
  background: var(--ice);
}
.email-day {
  background: var(--navy); color: white;
  font-family: 'Plus Jakarta Sans', sans-serif; font-size: 11px; font-weight: 800;
  padding: 4px 10px; border-radius: 6px; white-space: nowrap;
}
.email-obj { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 13px; font-weight: 800; color: var(--navy); }
.email-tag { margin-left: auto; font-size: 9px; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; padding: 3px 10px; border-radius: 5px; }
.et-hook { background: rgba(239,68,68,0.1); color: var(--red); }
.et-proof { background: rgba(52,199,123,0.1); color: var(--success); }
.et-obj { background: rgba(245,158,11,0.1); color: var(--warn); }
.et-urg { background: rgba(139,92,246,0.1); color: var(--purple); }
.email-body { padding: 18px 20px; }
.email-from { font-size: 10px; color: var(--mid); margin-bottom: 4px; }
.email-subj { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 14px; font-weight: 800; color: var(--navy); margin-bottom: 14px; border-bottom: 1px solid var(--border); padding-bottom: 10px; }
.email-content { font-size: 13px; line-height: 1.9; color: #3a4a6b; }
.email-content strong { color: var(--navy); font-weight: 700; }
.email-content em { color: var(--blue); font-style: normal; font-weight: 600; }
.email-content p { margin-bottom: 10px; }
.email-content p:last-child { margin-bottom: 0; }
.email-sig { margin-top: 16px; padding-top: 12px; border-top: 1px solid var(--border); font-size: 12px; color: var(--mid); }

/* TIMELINE */
.timeline { display: flex; flex-direction: column; gap: 0; margin-bottom: 24px; }
.tl-item { display: grid; grid-template-columns: 80px 1fr; gap: 0; }
.tl-left {
  display: flex; flex-direction: column; align-items: center; padding: 0 16px;
}
.tl-dot {
  width: 36px; height: 36px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 14px; font-weight: 800; flex-shrink: 0; margin-top: 12px;
  font-family: 'Plus Jakarta Sans', sans-serif;
}
.td-wa { background: rgba(37,211,102,0.15); color: var(--wa-d); }
.td-wa2 { background: rgba(37,211,102,0.25); color: var(--wa-d); }
.td-email { background: var(--ice); color: var(--blue); }
.td-call { background: rgba(249,115,22,0.15); color: #c2410c; }
.td-close { background: rgba(52,199,123,0.15); color: var(--success); }
.tl-line { flex: 1; width: 2px; background: var(--border); margin: 4px 0; }
.tl-item:last-child .tl-line { display: none; }
.tl-right { padding: 12px 0 20px; }
.tl-time { font-size: 10px; font-weight: 800; letter-spacing: 1px; color: var(--mid); text-transform: uppercase; margin-bottom: 4px; }
.tl-title { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 14px; font-weight: 800; color: var(--navy); margin-bottom: 4px; }
.tl-desc { font-size: 12px; color: var(--mid); line-height: 1.5; }
.tl-desc strong { color: var(--navy); font-weight: 700; }

/* RULES */
.rules-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
.rule-card { border-radius: 12px; padding: 16px; border: 1.5px solid; }
.rule-do { background: rgba(52,199,123,0.04); border-color: rgba(52,199,123,0.3); }
.rule-dont { background: rgba(239,68,68,0.04); border-color: rgba(239,68,68,0.2); }
.rule-title { font-size: 11px; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; margin-bottom: 10px; }
.rule-do .rule-title { color: var(--success); }
.rule-dont .rule-title { color: var(--red); }
.rule-item { font-size: 12px; color: #3a4a6b; line-height: 1.6; padding: 4px 0; border-bottom: 1px solid rgba(0,0,0,0.05); }
.rule-item:last-child { border-bottom: none; }
</style>
</head>
<body>

<header>
  <div class="h-left">
    <h1>📲 Script Flux C — Après Optin · Réparateur du Peuple</h1>
    <p>WhatsApp Setter · Appel si hésitation · Séquence Email · Géré par le setter</p>
  </div>
  <div class="h-pills">
    <span class="hpill hp-wa">💬 WhatsApp</span>
    <span class="hpill hp-o">📞 Appel optionnel</span>
    <span class="hpill hp-b">📧 5 Emails</span>
    <span class="hpill hp-p">7 jours</span>
  </div>
</header>

<div class="wrap">

  <!-- INTRO -->
  <div class="intro-grid" style="margin-top:8px">
    <div class="ig"><div class="ig-l">Déclencheur</div><div class="ig-v">Remplissage optin</div></div>
    <div class="ig"><div class="ig-l">Canal principal</div><div class="ig-v">WhatsApp setter</div></div>
    <div class="ig"><div class="ig-l">Canal secondaire</div><div class="ig-v">Email automatique</div></div>
    <div class="ig"><div class="ig-l">Appel</div><div class="ig-v">Si hésitation seulement</div></div>
  </div>

  <!-- FLOW -->
  <div class="flow">
    <h3>🗺️ Vue d'ensemble — Flux C</h3>
    <div class="flow-main">
      <div class="fstep fs-navy"><span class="fi">📋</span>Optin rempli</div>
      <div class="farr">→</div>
      <div class="fstep fs-wa"><span class="fi">💬</span>WA setter<br>immédiat</div>
      <div class="farr">→</div>
      <div class="fstep fs-blue"><span class="fi">🔍</span>Qualification<br>WA</div>
      <div class="farr">→</div>
      <div class="fstep fs-green"><span class="fi">💰</span>Close<br>en WA</div>
      <div class="farr">→</div>
      <div class="fstep fs-green"><span class="fi">✅</span>Vente Pro<br>397€</div>
    </div>
    <div class="flow-branch">
      <div class="fstep fs-blue" style="opacity:0;min-width:80px"></div>
      <div class="farr" style="opacity:0">→</div>
      <div class="fstep fs-blue" style="opacity:0;min-width:80px"></div>
      <div class="farr" style="opacity:0">→</div>
      <div class="fstep fs-blue" style="opacity:0;min-width:80px"></div>
      <div class="farr">↓ hésite</div>
      <div class="fstep fs-warn"><span class="fi">📞</span>Appel<br>proposé</div>
      <div class="farr">→</div>
      <div class="fstep fs-green"><span class="fi">✅</span>Close<br>appel</div>
    </div>
    <div class="flow-branch" style="border-top:none; padding-top:4px">
      <div class="fstep fs-blue" style="opacity:0;min-width:80px"></div>
      <div class="farr" style="opacity:0">→</div>
      <div class="fstep fs-blue" style="opacity:0;min-width:80px"></div>
      <div class="farr" style="opacity:0">→</div>
      <div class="fstep fs-blue" style="opacity:0;min-width:80px"></div>
      <div class="farr">↓ pas de budget</div>
      <div class="fstep fs-purple"><span class="fi">⚡</span>Downsell<br>Starter 97€</div>
    </div>
    <div style="margin-top:12px;padding-top:12px;border-top:1px dashed var(--border);font-size:11px;color:var(--mid)">
      📧 <strong>En parallèle :</strong> Séquence de 5 emails automatiques sur 7 jours — tourne en fond quoi qu'il arrive
    </div>
  </div>

  <!-- TIMELINE -->
  <div class="sdiv">Chronologie complète</div>
  <div class="timeline">
    <div class="tl-item">
      <div class="tl-left"><div class="tl-dot td-wa">💬</div><div class="tl-line"></div></div>
      <div class="tl-right">
        <div class="tl-time">J+0 · Dans les 5 minutes</div>
        <div class="tl-title">Premier message WhatsApp setter</div>
        <div class="tl-desc">Dès que l'optin est reçu. Le setter envoie le 1er message de bienvenue. <strong>Jamais plus de 5 min de délai</strong> — le prospect est encore chaud.</div>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-left"><div class="tl-dot td-email">📧</div><div class="tl-line"></div></div>
      <div class="tl-right">
        <div class="tl-time">J+0 · Automatique</div>
        <div class="tl-title">Email #1 — Lien VSL</div>
        <div class="tl-desc">Envoyé automatiquement dès l'optin. Le prospect reçoit le lien de la VSL par email en même temps que le WA.</div>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-left"><div class="tl-dot td-wa2">💬</div><div class="tl-line"></div></div>
      <div class="tl-right">
        <div class="tl-time">J+0 · Conversation WA</div>
        <div class="tl-title">Qualification + Close en WA</div>
        <div class="tl-desc">Le setter qualifie, pitch l'offre, tente le close. <strong>Si il hésite → proposer un appel.</strong> Si pas de budget → Starter.</div>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-left"><div class="tl-dot td-email">📧</div><div class="tl-line"></div></div>
      <div class="tl-right">
        <div class="tl-time">J+1 → J+7 · Automatique</div>
        <div class="tl-title">Emails #2 à #5 — Séquence de relance</div>
        <div class="tl-desc">Envoyés automatiquement. Tournent en fond quelle que soit l'issue du WA. Réchauffent les prospects qui n'ont pas répondu.</div>
      </div>
    </div>
    <div class="tl-item">
      <div class="tl-left"><div class="tl-dot td-wa">💬</div><div class="tl-line"></div></div>
      <div class="tl-right">
        <div class="tl-time">J+1 · Si pas de réponse WA</div>
        <div class="tl-title">Relance WA J+1</div>
        <div class="tl-desc">Si le prospect n'a pas répondu au premier message. <strong>Maximum 3 relances WA sur 7 jours.</strong></div>
      </div>
    </div>
  </div>

  <!-- ══════════════════════════
       PARTIE 1 — WA SETTER
  ══════════════════════════ -->
  <div class="sdiv">Partie 1 — Séquence WhatsApp Setter</div>

  <!-- MSG 1 — BIENVENUE -->
  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-wa">1</div>
      <div>
        <div class="ph-title">Message de bienvenue — J+0 · Dans les 5 min</div>
        <div class="ph-sub">Premier contact · Chaud et naturel · Pas de pitch</div>
      </div>
      <div class="ph-tag pt-wa">💬 WA</div>
    </div>
    <div class="wa-chat">
      <div class="wa-date">Aujourd'hui</div>
      <div class="wa-msg us">
        <div class="wa-sender">Setter</div>
        <div class="wa-bubble us">Salut [Prénom] ! 👋<br><br>C'est [Prénom setter], je t'écris de la part du Réparateur du Peuple.<br><br>Tu viens de demander des infos sur la formation — je voulais juste me présenter et voir si t'avais des questions.<br><br>T'as eu le temps de regarder la vidéo ?</div>
        <div class="wa-time">14:32 ✓✓</div>
      </div>
    </div>
    <div class="phone-body">
      <div class="warn-note"><strong>⚠️ Règle :</strong> Ce premier message ne parle pas de prix, pas d'offre. Juste une prise de contact humaine. Finir par une question fermée simple.</div>
    </div>
  </div>

  <!-- VARIANTES RÉPONSE -->
  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-wa">2</div>
      <div>
        <div class="ph-title">Réponses selon ce qu'il dit</div>
        <div class="ph-sub">3 cas possibles — adapter la réponse</div>
      </div>
      <div class="ph-tag pt-wa">💬 WA</div>
    </div>
    <div class="wa-chat">
      <div class="wa-date">Cas A — Il a regardé la VSL</div>
      <div class="wa-msg them">
        <div class="wa-bubble them">"Ouais j'ai vu, c'est intéressant"</div>
        <div class="wa-time">14:35</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">"Super ! Qu'est-ce qui t'a le plus parlé dans la vidéo ?<br><br>Et dis-moi — t'es dans quelle situation là, t'as un job, t'es étudiant ?"</div>
        <div class="wa-time">14:36 ✓✓</div>
      </div>
    </div>
    <div class="wa-chat" style="margin-top:2px">
      <div class="wa-date">Cas B — Il n'a pas encore regardé</div>
      <div class="wa-msg them">
        <div class="wa-bubble them">"Pas encore eu le temps"</div>
        <div class="wa-time">14:40</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">"Pas de souci ! Elle fait 10-12 min, tu peux la regarder quand tu veux : [LIEN VSL] 🎬<br><br>En attendant dis-moi — t'es dans quelle situation ? T'as un job, t'es étudiant ?"</div>
        <div class="wa-time">14:41 ✓✓</div>
      </div>
    </div>
    <div class="wa-chat" style="margin-top:2px">
      <div class="wa-date">Cas C — Il pose directement une question sur le prix</div>
      <div class="wa-msg them">
        <div class="wa-bubble them">"C'est quoi les tarifs ?"</div>
        <div class="wa-time">14:38</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">"Je vais te donner tous les détails 🙌<br><br>Mais d'abord j'ai besoin de comprendre ta situation pour voir quelle option est la plus adaptée pour toi.<br><br>T'es dans quelle situation là — t'as un job, t'es étudiant ?"</div>
        <div class="wa-time">14:39 ✓✓</div>
      </div>
    </div>
  </div>

  <!-- QUALIFICATION -->
  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-blue">3</div>
      <div>
        <div class="ph-title">Qualification — 3 questions dans l'ordre</div>
        <div class="ph-sub">Une question à la fois · Attendre la réponse avant d'envoyer la suivante</div>
      </div>
      <div class="ph-tag pt-wa">💬 WA</div>
    </div>
    <div class="wa-chat">
      <div class="wa-msg us">
        <div class="wa-sender">Q1 — Situation</div>
        <div class="wa-bubble us">"T'es dans quelle situation là ? T'as un job, t'es étudiant, ou t'as pas d'activité en ce moment ?"</div>
        <div class="wa-time">✓✓</div>
      </div>
      <div class="wa-msg them">
        <div class="wa-bubble them">[Il répond]</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-sender">Q2 — Objectif</div>
        <div class="wa-bubble us">"Et c'est quoi ton objectif — juste un complément de revenus ou tu veux vraiment en faire quelque chose de sérieux ?"</div>
        <div class="wa-time">✓✓</div>
      </div>
      <div class="wa-msg them">
        <div class="wa-bubble them">[Il répond]</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-sender">Q3 — Budget</div>
        <div class="wa-bubble us">"Dernière chose — si c'est vraiment fait pour toi, t'es dans la capacité d'investir quelques centaines d'euros pour apprendre quelque chose qui peut te rapporter beaucoup plus ?"</div>
        <div class="wa-time">✓✓</div>
      </div>
    </div>
    <div class="phone-body">
      <div class="note"><strong>💡 Lire les réponses avant de continuer</strong> — si il dit "juste un complément" → penser Starter. Si il dit "quelque chose de sérieux" → viser la Pro direct.</div>
    </div>
  </div>

  <!-- ROUTES -->
  <div class="routes">
    <div class="rc rc-g">
      <div class="rc-title">✅ Qualifié → Close WA</div>
      <div class="rc-body">Budget ok · Objectif sérieux · Disponible<br><br>→ <strong>Pitcher l'offre et tenter le close directement en WA</strong></div>
    </div>
    <div class="rc rc-o">
      <div class="rc-title">🤔 Hésitant → Proposer appel</div>
      <div class="rc-body">Intéressé mais pas sûr · Beaucoup de questions<br><br>→ <strong>Proposer un appel de 15 min pour lever les doutes</strong></div>
    </div>
    <div class="rc rc-w">
      <div class="rc-title">⚡ Petit budget → Starter</div>
      <div class="rc-body">Budget insuffisant pour la Pro<br><br>→ <strong>Proposer la Starter 97€ comme point d'entrée</strong></div>
    </div>
  </div>

  <!-- CLOSE EN WA -->
  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-green">4</div>
      <div>
        <div class="ph-title">Close direct en WA — Prospect qualifié</div>
        <div class="ph-sub">Pitch condensé + prix + lien · Ne pas appeler si c'est pas nécessaire</div>
      </div>
      <div class="ph-tag pt-close">Close</div>
    </div>
    <div class="wa-chat">
      <div class="wa-msg us">
        <div class="wa-sender">Setter — Pitch</div>
        <div class="wa-bubble us">"Ok t'as exactement le profil pour que ça marche 🔥<br><br>La formation Pro c'est la formule complète :<br>→ Vidéos terrain filmées en POV<br>→ Mes fournisseurs directs aux prix pros<br>→ Comment trouver tes clients dès la semaine 1<br>→ Lives hebdo en direct<br>→ Groupe privé<br>→ Accès au réseau de clients en sous-traitance<br><br>Et la garantie : <strong>500€ en 90 jours ou remboursement complet</strong>."</div>
        <div class="wa-time">✓✓</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-sender">Setter — Prix</div>
        <div class="wa-bubble us">"C'est <strong>397€</strong> en une fois, ou <strong>3 × 133€</strong> si tu préfères étaler.<br><br>En 8 réparations t'as tout rentabilisé.<br><br>T'en penses quoi ? 🙌"</div>
        <div class="wa-time">✓✓</div>
      </div>
    </div>
    <div class="phone-body">
      <div class="warn-note"><strong>⚠️ Après "T'en penses quoi ?" — ne rien envoyer.</strong> Attendre la réponse. Si pas de réponse après 2h, une seule relance : "T'as pu voir ça ?"</div>
    </div>
  </div>

  <!-- APPEL SI HÉSITATION -->
  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-warn">5</div>
      <div>
        <div class="ph-title">Proposer l'appel — Si il hésite en WA</div>
        <div class="ph-sub">Après 1-2 objections non résolues en WA · Proposer naturellement</div>
      </div>
      <div class="ph-tag pt-call">📞 Appel</div>
    </div>
    <div class="wa-chat">
      <div class="wa-msg them">
        <div class="wa-bubble them">"Je sais pas trop... j'ai encore des questions"</div>
        <div class="wa-time">15:20</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">"C'est totalement normal d'avoir des questions 🙂<br><br>Écoute — plutôt que d'écrire des pavés ici, on peut faire un rapide appel de 15-20 min pour que je réponde à tout d'un coup.<br><br>T'es dispo quand ? Ce soir, demain matin ?"</div>
        <div class="wa-time">15:21 ✓✓</div>
      </div>
      <div class="wa-msg them">
        <div class="wa-bubble them">"Ce soir vers 19h ça marche"</div>
        <div class="wa-time">15:25</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">"Parfait ! Je t'appelle à 19h pile 🙌<br><br>Note le dans ton agenda pour pas rater ça."</div>
        <div class="wa-time">15:26 ✓✓</div>
      </div>
    </div>
    <div class="phone-body">
      <div class="note"><strong>💡 Message de rappel</strong> — 30 min avant l'appel envoyer : "Hé [Prénom], on se retrouve dans 30 min 🙌 À tout de suite !"</div>
    </div>
  </div>

  <!-- ══════════════════════════
       PARTIE 2 — SCRIPT APPEL
  ══════════════════════════ -->
  <div class="sdiv">Partie 2 — Script Appel · Si hésitation en WA</div>

  <div class="call-step">
    <div class="call-step-head">
      <div class="cs-num">1</div>
      <div class="cs-title">Ouverture — Brise-glace</div>
      <div class="cs-dur">1–2 min</div>
    </div>
    <div class="call-step-body">
      <div class="call-line speaker">"Salut [Prénom] ! C'est [Prénom], du Réparateur du Peuple. Ça va ? Tu peux parler ?"</div>
      <div class="call-line speaker">"Super. Merci d'avoir pris ce créneau — t'as regardé la vidéo au final ?"</div>
      <div class="call-cue">→ Écouter. Ne pas couper. Laisser parler.</div>
    </div>
  </div>

  <div class="call-step">
    <div class="call-step-head">
      <div class="cs-num">2</div>
      <div class="cs-title">Diagnostic — Comprendre ce qui bloque</div>
      <div class="cs-dur">3–5 min</div>
    </div>
    <div class="call-step-body">
      <div class="call-line speaker">"Ok, dis-moi — qu'est-ce qui t'a intéressé dans la vidéo ?"</div>
      <div class="call-line speaker">"Et c'est quoi le truc qui t'a empêché de te décider jusqu'ici ?"</div>
      <div class="call-cue">→ Identifier LA vraie objection. Souvent ce n'est pas celle qu'il dit en premier.</div>
      <div class="call-line speaker">"Si ce problème-là n'existait pas, t'aurais sauté dessus ?"</div>
      <div class="call-cue">→ Si il dit oui → l'objection est réelle et traitable. Si non → il y a autre chose, creuser.</div>
    </div>
  </div>

  <div class="call-step">
    <div class="call-step-head">
      <div class="cs-num">3</div>
      <div class="cs-title">Traitement des objections à l'oral</div>
      <div class="cs-dur">3–5 min</div>
    </div>
    <div class="call-step-body">
      <div class="call-line"><strong>Si "c'est trop cher" :</strong><br>"Par rapport à quoi ? En 8 réparations t'as tout rentabilisé. Et si t'arrives pas à 500€ en 90 jours — je te rembourse. T'as aucun risque."</div>
      <div class="call-line"><strong>Si "j'ai peur de pas y arriver" :</strong><br>"C'est normal. Tous mes élèves avaient cette peur. C'est pour ça que les lives hebdo existent — t'es jamais seul. Et la garantie est là si ça marche pas."</div>
      <div class="call-line"><strong>Si "j'ai besoin d'y réfléchir" :</strong><br>"Je comprends. Mais dis-moi — c'est quoi le truc concret qui te retient ? Le prix ? Le fait que ça marche vraiment ? Qu'on réponde à ça maintenant."</div>
      <div class="call-line"><strong>Si "j'ai pas le budget" :</strong><br>"Ok. Écoute, j'ai aussi une option à 97€ — la formation vidéo seule pour démarrer. Ça te permettrait de faire tes premières réparations, rentabiliser, et rejoindre la Pro après si tu veux aller plus loin."</div>
    </div>
  </div>

  <div class="call-step">
    <div class="call-step-head">
      <div class="cs-num">4</div>
      <div class="cs-title">Close à l'oral — Envoyer le lien pendant l'appel</div>
      <div class="cs-dur">1–2 min</div>
    </div>
    <div class="call-step-body">
      <div class="call-line speaker">"Ok donc on est d'accord que c'est fait pour toi ?"</div>
      <div class="call-line speaker">"Parfait. Je t'envoie le lien de paiement sur WhatsApp maintenant. On reste en ligne le temps que tu valides."</div>
      <div class="call-cue">→ Envoyer le lien immédiatement pendant qu'il est encore au téléphone. Ne pas raccrocher avant qu'il ait payé.</div>
    </div>
  </div>

  <!-- ══════════════════════════
       PARTIE 3 — RELANCES WA
  ══════════════════════════ -->
  <div class="sdiv">Partie 3 — Relances WhatsApp · Si pas de réponse</div>

  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-wa">J+0</div>
      <div>
        <div class="ph-title">Relance WA — 2h après le premier message sans réponse</div>
      </div>
      <div class="ph-tag pt-wa">💬 WA</div>
    </div>
    <div class="wa-chat">
      <div class="wa-msg us">
        <div class="wa-bubble us">"Hé [Prénom], tu reçois mes messages ? 🙂"</div>
        <div class="wa-time">✓✓</div>
      </div>
    </div>
    <div class="phone-body">
      <div class="note"><strong>💡 Court et simple.</strong> Pas de répétition du pitch. Juste vérifier s'il reçoit les messages.</div>
    </div>
  </div>

  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-wa">J+1</div>
      <div>
        <div class="ph-title">Relance WA — Le lendemain · Preuve sociale</div>
      </div>
      <div class="ph-tag pt-wa">💬 WA</div>
    </div>
    <div class="wa-chat">
      <div class="wa-msg us">
        <div class="wa-bubble us">"Salut [Prénom] ! Je pensais à toi — un des élèves vient de me partager ça 👇"</div>
        <div class="wa-time">✓✓</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">[Screenshot résultat / témoignage élève]</div>
        <div class="wa-time">✓✓</div>
      </div>
      <div class="wa-msg us">
        <div class="wa-bubble us">"C'est possible pour toi aussi. T'es toujours dispo pour qu'on en parle ? 🙌"</div>
        <div class="wa-time">✓✓</div>
      </div>
    </div>
  </div>

  <div class="phone-wrap">
    <div class="phone-header">
      <div class="ph-step ps-wa">J+3</div>
      <div>
        <div class="ph-title">Relance WA — 3 jours · Dernière tentative</div>
      </div>
      <div class="ph-tag pt-wa">💬 WA</div>
    </div>
    <div class="wa-chat">
      <div class="wa-msg us">
        <div class="wa-bubble us">"Hé [Prénom], dernière fois que je te contacte là-dessus 🙂<br><br>Si c'est pas le bon moment, pas de souci — les formations restent disponibles.<br><br>Si jamais tu veux qu'on en parle, t'as juste à répondre ici 👊"</div>
        <div class="wa-time">✓✓</div>
      </div>
    </div>
    <div class="phone-body">
      <div class="warn-note"><strong>⚠️ Après cette 3e relance — stop sur WA.</strong> La séquence email continue en fond. Ne pas harceler.</div>
    </div>
  </div>

  <!-- ══════════════════════════
       PARTIE 4 — EMAILS
  ══════════════════════════ -->
  <div class="sdiv">Partie 4 — Séquence Email Automatique · 5 emails sur 7 jours</div>

  <div class="note" style="margin-bottom:16px">
    <strong>💡 Ces emails tournent automatiquement</strong> dès l'optin — indépendamment de ce qui se passe en WA. Même si le setter a déjà closé, ils partent quand même. Ça ne pose pas de problème — ça renforce la décision d'achat pour ceux qui ont payé, et ça relance les autres.
  </div>

  <!-- EMAIL 1 -->
  <div class="email-card">
    <div class="email-header">
      <span class="email-day">J+0</span>
      <div class="email-obj">Email #1 — Immédiat après optin</div>
      <span class="email-tag et-hook">Hook</span>
    </div>
    <div class="email-body">
      <div class="email-from">De : Le Réparateur du Peuple · À : [Prénom]</div>
      <div class="email-subj">🔧 Ta vidéo gratuite est prête</div>
      <div class="email-content">
        <p>Salut [Prénom],</p>
        <p>C'est <strong>[Prénom]</strong>, le Réparateur du Peuple.</p>
        <p>Tu viens de demander des infos sur la formation — la vidéo qui explique tout t'attend ici :<br><strong>→ [LIEN VSL]</strong></p>
        <p>Dans cette vidéo (10-12 min), je te montre <em>exactement</em> comment des mecs de ton âge gagnent 500€+ par mois en réparant des téléphones — sans diplôme, sans local, sans capital de départ.</p>
        <p>Regarde-la maintenant pendant que c'est frais.</p>
        <p>À tout de suite,<br>[Prénom]</p>
      </div>
    </div>
  </div>

  <!-- EMAIL 2 -->
  <div class="email-card">
    <div class="email-header">
      <span class="email-day">J+1</span>
      <div class="email-obj">Email #2 — Le lendemain</div>
      <span class="email-tag et-hook">Terrain réel</span>
    </div>
    <div class="email-body">
      <div class="email-from">De : Le Réparateur du Peuple · À : [Prénom]</div>
      <div class="email-subj">50€ en 20 minutes — voilà exactement ce qui s'est passé</div>
      <div class="email-content">
        <p>Salut [Prénom],</p>
        <p>Hier matin, 9h20. Je suis chez un client dans le 93. Un iPhone avec l'écran fissuré.</p>
        <p>20 minutes plus tard — <strong>50€ dans la poche</strong>. Proprement. Sans boss. Sans caisse enregistreuse.</p>
        <p>C'est ça la réparation téléphone quand tu sais ce que tu fais.</p>
        <p>Si t'as pas encore regardé la vidéo, elle est toujours là :<br><strong>→ [LIEN VSL]</strong></p>
        <p>[Prénom]</p>
      </div>
    </div>
  </div>

  <!-- EMAIL 3 -->
  <div class="email-card">
    <div class="email-header">
      <span class="email-day">J+3</span>
      <div class="email-obj">Email #3 — J+3</div>
      <span class="email-tag et-proof">Preuve sociale</span>
    </div>
    <div class="email-body">
      <div class="email-from">De : Le Réparateur du Peuple · À : [Prénom]</div>
      <div class="email-subj">Ce qu'il m'a écrit après sa première réparation 👀</div>
      <div class="email-content">
        <p>Salut [Prénom],</p>
        <p>Un de mes élèves — qui fait maintenant partie de mon réseau de réparateurs — m'a envoyé ça il y a quelques semaines :</p>
        <p><em>[Insérer screenshot ou citation du témoignage]</em></p>
        <p>Ce mec avait jamais réparé un téléphone de sa vie avant de rejoindre la formation.</p>
        <p>Maintenant il gagne de l'argent toutes les semaines. Et il reçoit des missions via mon réseau en plus de ses propres clients.</p>
        <p>Si tu veux en savoir plus sur comment il a fait :<br><strong>→ [LIEN VSL]</strong></p>
        <p>[Prénom]</p>
      </div>
    </div>
  </div>

  <!-- EMAIL 4 -->
  <div class="email-card">
    <div class="email-header">
      <span class="email-day">J+5</span>
      <div class="email-obj">Email #4 — J+5</div>
      <span class="email-tag et-obj">Objections</span>
    </div>
    <div class="email-body">
      <div class="email-from">De : Le Réparateur du Peuple · À : [Prénom]</div>
      <div class="email-subj">T'as peut-être peur de ça...</div>
      <div class="email-content">
        <p>Salut [Prénom],</p>
        <p>Je reçois souvent ces questions :</p>
        <p><strong>"C'est compliqué à apprendre ?"</strong><br>Non. Les vidéos montrent exactement les gestes — comme si t'étais avec moi sur le terrain. Et les lives hebdo sont là pour tes questions.</p>
        <p><strong>"J'ai pas de clients"</strong><br>Je t'apprends exactement comment en trouver dès la semaine 1 — Leboncoin, Facebook, ton quartier. Et t'as accès à mon réseau de clients en sous-traitance.</p>
        <p><strong>"J'ai jamais réparé un téléphone"</strong><br>Tous mes élèves étaient partis de zéro. C'est même mieux.</p>
        <p><strong>"Et si ça marche pas ?"</strong><br>Garantie 500€ en 90 jours — sinon remboursement complet.</p>
        <p>T'as encore des doutes ?<br><strong>→ [LIEN VSL]</strong> — tout est expliqué en détail.</p>
        <p>[Prénom]</p>
      </div>
    </div>
  </div>

  <!-- EMAIL 5 -->
  <div class="email-card">
    <div class="email-header">
      <span class="email-day">J+7</span>
      <div class="email-obj">Email #5 — J+7</div>
      <span class="email-tag et-urg">Urgence</span>
    </div>
    <div class="email-body">
      <div class="email-from">De : Le Réparateur du Peuple · À : [Prénom]</div>
      <div class="email-subj">Je ferme les accès bientôt</div>
      <div class="email-content">
        <p>Salut [Prénom],</p>
        <p>Les places à tarif de lancement sont limitées — je veux m'assurer que les gens que j'accepte dans la formation sont vraiment prêts à se lancer.</p>
        <p>Si t'es encore hésitant, c'est le moment de me poser tes dernières questions — réponds directement à cet email ou écris-moi sur WhatsApp.</p>
        <p>Et si le budget est un frein, j'ai aussi une option d'entrée à <strong>97€</strong> pour démarrer avec les bases :<br><strong>→ [LIEN PAGE STARTER]</strong></p>
        <p>Quoi qu'il arrive, je te souhaite la réussite.</p>
        <p>[Prénom]<br>Le Réparateur du Peuple</p>
      </div>
    </div>
  </div>

  <!-- RÈGLES D'OR -->
  <div class="sdiv">Règles d'or du Flux C</div>

  <div class="rules-grid">
    <div class="rule-card rule-do">
      <div class="rule-title">✅ Toujours faire</div>
      <div class="rule-item">→ Premier WA dans les 5 minutes après l'optin</div>
      <div class="rule-item">→ Qualifier avant de pitcher le prix</div>
      <div class="rule-item">→ Finir chaque message par une question</div>
      <div class="rule-item">→ Envoyer le lien pendant l'appel si call</div>
      <div class="rule-item">→ Rester naturel — parler comme à un pote</div>
      <div class="rule-item">→ Laisser tourner les emails en fond quoi qu'il arrive</div>
    </div>
    <div class="rule-card rule-dont">
      <div class="rule-title">❌ Ne jamais faire</div>
      <div class="rule-item">→ Envoyer le prix sans avoir qualifié</div>
      <div class="rule-item">→ Plus de 3 relances WA sur un prospect</div>
      <div class="rule-item">→ Meubler le silence après le prix</div>
      <div class="rule-item">→ Pitcher la Starter avant un vrai refus sur le budget</div>
      <div class="rule-item">→ Appeler sans avoir proposé le créneau en WA d'abord</div>
      <div class="rule-item">→ Raccrocher avant que le paiement soit validé</div>
    </div>
  </div>

</div>
</body>
</html>
