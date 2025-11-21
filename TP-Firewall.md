<hr>
<h1>pfSense – Segmentation IT / GUEST</h1>
<p>Configuration + Règles + Tests</p>
<hr>
<h2>Objectif</h2>
<p>Mettre en place une segmentation réseau via pfSense avec deux zones :</p>
<ul>
<li>
<p><strong>IT</strong> : accès complet à Internet</p>
</li>
<li>
<p><strong>GUEST</strong> : accès Internet limité (DNS/Web/Mail) + <strong>interdiction totale</strong> d’accéder au réseau IT</p>
</li>
</ul>
<hr>
<h2>1. Configuration initiale (Console pfSense)</h2>
<p>Assigner les interfaces puis configurer les IP :</p>

Interface | Mode | IPv4 | DHCP | Plage DHCP
-- | -- | -- | -- | --
WAN (em0) | DHCP | — | Oui | —
LAN (em1) | Static | 10.1.0.254/24 | Oui | 10.1.0.50–100
OPT1 (em2) | Static | 10.1.100.254/24 | Oui | 10.1.100.50–100


<hr>
<h2>2. Configuration des switches</h2>
<h3>SW-1 (IT)</h3>
<pre><code class="language-cli">hostname SW-1
ip domain-name formation.lab
no ip routing
interface Vlan1
 ip address 10.1.0.241 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.0.254
</code></pre>
<h3>SW-2 (GUEST)</h3>
<pre><code class="language-cli">hostname SW-2
ip domain-name formation.lab
no ip routing
interface Vlan1
 ip address 10.1.100.241 255.255.255.0
 no shutdown
exit
ip default-gateway 10.1.100.254
</code></pre>
<hr>
<h2>3. Configuration Web pfSense</h2>
<ol>
<li>
<p>Accès via <code>https://10.1.0.254</code></p>
</li>
<li>
<p>Setup Wizard (changer le mot de passe admin)</p>
</li>
<li>
<p>Renommer les interfaces :</p>
<ul>
<li>
<p>LAN → <code>IT_IF</code></p>
</li>
<li>
<p>OPT1 → <code>GUEST_IF</code></p>
</li>
</ul>
</li>
<li>
<p>Mettre à jour pfSense (System &gt; Update)</p>
</li>
</ol>
<hr>
<h2>4. Règles du pare-feu</h2>
<h3>4.1 Alias</h3>
<p>(<strong>Firewall &gt; Aliases</strong>)</p>
<ul>
<li>
<p><strong>IT_Network</strong> → 10.1.0.0/24</p>
</li>
<li>
<p><strong>GUEST_Network</strong> → 10.1.100.0/24</p>
</li>
<li>
<p><strong>DNS_External</strong> → 1.1.1.1</p>
</li>
</ul>
<hr>
<h3>4.2 Interface IT_IF</h3>
<p>La règle par défaut « allow all IPv4 » suffit.<br>
Supprimer la règle IPv6 si inutile.</p>
<hr>
<h3>4.3 Interface GUEST_IF</h3>
<h4>Règle 1 – DNS</h4>
<p>Autoriser DNS vers pfSense et DNS externe.</p>
<pre><code>Action: Pass
Protocol: TCP/UDP
Source: GUEST_Network
Destination: This Firewall (53)
Destination: DNS_External (53)
Description: Allow DNS
</code></pre>
<h4>Règle 2 – Web</h4>
<pre><code>Action: Pass
Protocol: TCP
Source: GUEST_Network
Destination: Any
Ports: 80, 443
Description: Web access
</code></pre>
<h4>Règle 3 – Mail</h4>
<pre><code>Action: Pass
Protocol: TCP
Source: GUEST_Network
Destination: Any
Ports: 25, 465, 143, 993
Description: Mail access
</code></pre>
<h4>Isolation IT</h4>
<p>Aucune règle permettant un accès vers <strong>IT_Network</strong> → blocage assuré via le <em>deny all</em> implicite.</p>
<hr>
<h2>5. Vérifications (sans ICMP)</h2>
<h3>5.1 Depuis GUEST-01</h3>
<h4>A. IP (DHCP)</h4>
<pre><code class="language-bash">ip a
</code></pre>
<p>Doit afficher une IP <code>10.1.100.x</code>.</p>
<h4>B. DNS</h4>
<pre><code class="language-bash">dig google.com
</code></pre>
<p>Résolution attendue.</p>
<h4>C. Web</h4>
<p>Navigation vers <code>https://www.google.com</code> → OK.</p>
<h4>D. Isolation IT</h4>
<p>Accès vers <code>https://10.1.0.254</code> → timeout (bloqué).</p>
<hr>
<h3>5.2 Depuis PC-01 (IT)</h3>
<ul>
<li>
<p>IP : <code>10.1.0.x</code></p>
</li>
<li>
<p>DNS : <code>nslookup google.com</code> → OK</p>
</li>
<li>
<p>Web : n’importe quel site → OK</p>
</li>
<li>
<p>Ping/Autres services → autorisés</p>
</li>
</ul>
</body>
</html>