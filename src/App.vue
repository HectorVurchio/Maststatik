<script setup>
import maststatik3d from './assets/maststatik-3d.png'
import geometrieeingabe from './assets/geometrieeingabe.png'
</script>

<template>
<main>
<article>
<header>
<div class="date"><time datetime="2026-12-07">7. Dezember 2026</time> · Konzeptphase</div>
<h1>Maststatik · Projektstand</h1>
<p>Maststatik ist eine geplante Desktop-Anwendung für Windows zur Modellierung und Berechnung von Stahlgittermasten für Freileitungen. Modellierung und Berechnung sollen lokal auf dem Rechner erfolgen. In der Konzeptphase legen wir die Benutzeroberfläche, die Wege zur Geometrieeingabe und den Funktionsumfang der ersten Version fest.</p>
</header>

<section>
<h2>Grafische Benutzeroberfläche und 3D-Ansicht</h2>
<p>Der Mast steht im Mittelpunkt der Anwendung. In der 3D-Ansicht lässt sich das Modell drehen, verschieben und vergrößern. Stäbe und Knoten können direkt ausgewählt werden. Für die Navigation in der 3D-Ansicht dient FreeCAD als Vorbild. Die Ansicht soll sich um einen ausgewählten Knoten drehen und auf den gesamten Mast einpassen lassen.</p>
<figure><img :src="maststatik3d" alt="Entwurf der Windows-Oberfläche von Maststatik mit Gittermast, hervorgehobener Diagonale und Eigenschaftsbereich."><figcaption>Abbildung 1. Entwurf der 3D-Ansicht und des Eigenschaftsbereichs. Die dargestellten Werte dienen als Beispiele.</figcaption></figure>
<ul>
<li><strong>Obere Werkzeugleiste.</strong> Modell öffnen oder importieren, Lastfall auswählen und zwischen Vorderansicht, Seitenansicht, Draufsicht und Isometrie wechseln.</li>
<li><strong>Zentrale 3D-Ansicht.</strong> Darstellung der Stabachsen und des XYZ-Koordinatensystems. Stäbe und Knoten lassen sich direkt auswählen. Vorgesehen sind orthografische und perspektivische Ansichten.</li>
<li><strong>Seitlicher Eigenschaftsbereich.</strong> Der ausgewählte Stab wird hervorgehoben. Der Bereich zeigt Stabnummer, Profil, Werkstoff, Länge sowie Anfangs- und Endknoten. Bei einem ausgewählten Knoten erscheinen seine Koordinaten und die Lasten des aktiven Lastfalls.</li>
<li><strong>Statusleiste.</strong> Anzeige der Modelleinheiten und der Koordinaten des ausgewählten Knotens.</li>
</ul>
<p>Für die Anwendungsoberfläche ist <strong>PySide6</strong> vorgesehen, für die 3D-Ansicht <strong>PyVista/VTK</strong>. PyVista und VTK sind Open-Source-Bibliotheken. PyVista steht unter der MIT-Lizenz, VTK unter der BSD-3-Klausel-Lizenz.</p>
</section>

<section>
<h2>Vier Wege zur Geometrieeingabe</h2>
<p>Alle vier Wege führen zu einem gemeinsamen Knoten- und Stabmodell. So lassen sich Geometrie und Anschlüsse in derselben 3D-Ansicht prüfen.</p>
<figure><img :src="geometrieeingabe" alt="LibreOffice Calc, Systemzeichnung, FreeCAD und Werkstattzeichnungen als Eingabequellen für ein gemeinsames Knoten- und Stabmodell."><figcaption>Abbildung 2. Vorgesehener Ablauf von den vier Eingabequellen bis zur Prüfung des Modells in der 3D-Ansicht.</figcaption></figure>
<h3>1. LibreOffice Calc</h3>
<p>Import aus einer <code>.ods</code>-Vorlage. Das Tabellenblatt für Knoten enthält die Knotennummer und die Koordinaten X, Y und Z. Das Tabellenblatt für Stäbe enthält die Stabnummer, den Anfangs- und Endknoten sowie Verweise auf Profil und Werkstoff.</p>
<h3>2. Systemzeichnung</h3>
<p>Die Stabachsen der Zeichnung werden in Knoten- und Stabtabellen überführt. Bei einer DXF-Datei können die Endpunkte der Achslinien als Ausgangspunkte dienen. Für gescannte Zeichnungen ist eine unterstützte Digitalisierung vorgesehen. Bei einer einzelnen Vorderansicht muss die Tiefenlage der Knoten aus einer weiteren Ansicht, aus Maßangaben oder aus einer bestätigten Symmetrieannahme ergänzt werden.</p>
<h3>3. FreeCAD</h3>
<p>Ein Exportwerkzeug soll die Linien oder Kanten, die in einer <code>.FCStd</code>-Datei die Stabachsen darstellen, in dieselben Tabellen überführen. Für Modelle mit Volumenkörpern ist noch festzulegen, wie die Stabachsen ermittelt werden.</p>
<h3>4. Werkstattzeichnungen</h3>
<p>Das Stabmodell wird anhand von Positionsnummern, Profilen, Maßangaben, Montageansichten und Anschlussdetails rekonstruiert. Die Anwender bestätigen die Lage der Knoten und die Anschlüsse in der 3D-Ansicht. Die Stablänge im Rechenmodell ergibt sich aus dem Abstand der Knoten. Die Zuschnittlänge beschreibt das gefertigte Bauteil. Aus den Anschlussdetails lassen sich mögliche Exzentrizitäten erkennen.</p>
</section>

<section>
<h2>Berechnungsdaten und offene Entscheidungen</h2>
<p>Neben der Geometrie sollen Profile, Werkstoffe, Lagerungen und Lastfälle erfasst werden. Für Knotenlasten sind zunächst Lastfall, Knoten und die Kraftkomponenten Fx, Fy und Fz vorgesehen. OpenSeesPy kommt als Rechenkern für die lokale Berechnung infrage.</p>
<p>Offen ist, wie Lasten eingegeben oder erzeugt werden, welche Berechnungen die erste Version abdeckt und welche Ergebnisse sie darstellt. Ebenfalls zu klären ist, ob sich Eigenschaften direkt im seitlichen Bereich oder über die Tabellen bearbeiten lassen.</p>
<p>Als erster Arbeitsablauf ist vorgesehen, einen Mast aus einer <code>.ods</code>-Datei zu importieren, in 3D zu prüfen und die Stabanschlüsse zu kontrollieren. Dieses Modell soll als Referenz für die Entwicklung der weiteren Eingabewege dienen.</p>
</section>
</article>
</main>
</template>

<style>
body{margin:0;background:#f6f7fa;color:#172131;font:clamp(1.125rem, 0.95rem + 0.5vw, 1.3rem)/1.6 system-ui,sans-serif}
main{max-width:960px;margin:auto;padding:clamp(20px,5vw,56px)}
header{border-bottom:1px solid #cbd4df;padding-bottom:22px;margin-bottom:32px}
h1,h2,h3{line-height:1.2}h1{font-size:clamp(2rem,6vw,3.55rem);margin:.35em 0}
h2{margin-top:1.8em}h3{margin:1.25em 0 .35em}
.date{color:#415670;font-weight:650}li+li{margin-top:.45em}
figure{margin:24px 0 32px}img{display:block;width:100%;height:auto;border-radius:8px}
figcaption{color:#3c4d64;font-size:1.05rem;margin-top:8px}
</style>
