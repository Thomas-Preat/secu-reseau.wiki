<html><body>
<!--StartFragment--><html><head></head><body><p>Voici la <strong>version condensée, structurée et prête à l’emploi au format Markdown pour un Wiki GitHub</strong>, dans le même style que les précédentes.</p>
<hr>
<h1>Laboratoire – Firewall pfSense</h1>
<p>Configuration IT / GUEST</p>
<h2>Objectif</h2>
<p>Mettre en place un pare-feu pfSense segmentant le réseau en deux zones :</p>
<ul>
<li>
<p><strong>IT</strong> : accès complet à Internet</p>
</li>
<li>
<p><strong>GUEST</strong> : accès restreint (DNS, Web, Mail) et <strong>isolement total</strong> du réseau IT</p>
</li>
</ul>
<hr>
<h1>1. Configuration initiale (Console pfSense)</h1>
<p>Attribuer les interfaces et configurer les IP :</p>

Interface | IP | DHCP | Plage DHCP
-- | -- | -- | --
WAN (em0) | DHCP | Oui | —
LAN (em1) | 10.1.0.254/24 | Oui | 10.1.0.50–100
OPT1 (em2) | 10.1.100.254/24 | Oui | 10.1.100.50–100


<h3>Isolation du réseau IT</h3>
<p>Aucune règle ne permet le trafic vers IT_Network → blocage automatique via le <em>deny all</em> implicite.</p>
<hr>
<h1>5. Vérification (sans ICMP)</h1>
<h2>5.1 Tests depuis GUEST-01</h2>
<h3>A. DHCP</h3>
<pre><code class="language-bash">ip a
</code></pre>
<p>Doit afficher une IP dans <code>10.1.100.0/24</code>.</p>
<h3>B. DNS</h3>
<pre><code class="language-bash">dig google.com
</code></pre>
<p>Doit répondre.</p>
<h3>C. Web</h3>
<p>Naviguer vers <code>https://www.google.com</code> → doit fonctionner.</p>
<h3>D. Isolement IT</h3>
<p>Tentative d’accès à <code>https://10.1.0.254</code> → timeout attendu.</p>
<hr>
<h2>5.2 Tests depuis PC-01 (IT)</h2>
<h3>A. DHCP</h3>
<p>IP dans <code>10.1.0.0/24</code>.</p>
<h3>B. Accès complet</h3>
<ul>
<li>
<p><code>ping 1.1.1.1</code></p>
</li>
<li>
<p><code>nslookup google.com</code></p>
</li>
<li>
<p>Accès Web</p>
</li>
</ul>
<p>Tout doit fonctionner.</p>
<hr>
<p>Si tu veux, je peux aussi te produire une version multi-pages façon Wiki GitHub (index / sections séparées) ou un modèle imprimable.</p></body></html><!--EndFragment-->
</body>
</html>