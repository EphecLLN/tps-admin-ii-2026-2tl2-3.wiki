<html><head></head><body><h1>DNS — Wiki</h1>
<h2>Structure des fichiers</h2>
<pre><code>~/DNS/
├── docker-compose.yml
├── dockerfile
├── named.conf
└── thomas.zone
</code></pre>
<hr>
<h2>dockerfile</h2>
<pre><code class="language-dockerfile"># Image officielle BIND9 version 9.18
FROM internetsystemsconsortium/bind9:9.18

# Crée le dossier cache et donne les droits à l'utilisateur bind
RUN mkdir -p /var/cache/bind &amp;&amp; chown -R bind:bind /etc/bind /var/cache/bind

# Lance BIND en foreground avec l'utilisateur bind
ENTRYPOINT ["/usr/sbin/named", "-u", "bind", "-c", "/etc/bind/named.conf", "-f"]
</code></pre>
<hr>
<h2>docker-compose.yml</h2>
<blockquote>
<p>Remplacer <code>XXXX</code> par le nom de ta zone.</p>
</blockquote>
<pre><code class="language-yaml">services:
  dns-prod:
    image: bind-custom          # Image construite localement avec docker build
    container_name: dns-prod
    ports:
      - "53:53/tcp"             # Port DNS TCP
      - "53:53/udp"             # Port DNS UDP
    volumes:
      - ./XXXX.zone:/var/cache/bind/XXXX.zone   # Remplacer XXXX par le nom de ta zone
      - ./named.conf:/etc/bind/named.conf:ro     # Config BIND en lecture seule
    restart: always             # Redémarre automatiquement au boot
</code></pre>
<hr>
<h2>named.conf</h2>
<blockquote>
<p>Remplacer <code>XXXX</code> par ton nom de zone.</p>
</blockquote>
<pre><code>options {
    directory "/var/cache/bind";    // Dossier de travail de BIND
    allow-query { any; };           // Autorise toutes les requêtes
    allow-query-cache { none; };    // Désactive le cache
    recursion no;                   // Pas de récursion
};

zone "XXXX.l2-1.ephec-ti.be." {
    type master;                    // Ce serveur est autoritaire
    file "/var/cache/bind/XXXX.zone";
    allow-transfer { none; };       // Interdit le transfert de zone
    inline-signing yes;             // DNSSEC : signature automatique
    dnssec-policy default;          // DNSSEC : clés gérées automatiquement
};
</code></pre>
<hr>
<h2>zone</h2>
<blockquote>
<p>Remplacer <code>XXXX</code> par ton nom de zone et <code>XXX.XXX.XXX.XXX</code> par tes IPs.<br>
Le serial est au format <code>AAAAMMJJNN</code> — <strong>incrémenter à chaque modification</strong>.</p>
</blockquote>
<pre><code class="language-dns">$TTL 86400

@   IN  SOA ns.XXXX.l2-1.ephec-ti.be. admin.XXXX.l2-1.ephec-ti.be. (
        XXXXXXXXXX  ; Serial AAAAMMJJNN — incrémenter à chaque modif
        3600        ; Refresh
        1800        ; Retry
        604800      ; Expire
        86400 )     ; Negative TTL

@       IN  NS  ns.XXXX.l2-1.ephec-ti.be.  ; Serveur NS de la zone
@       IN  A   XXX.XXX.XXX.XXX            ; IP de la zone racine

ns      IN  A   XXX.XXX.XXX.XXX   ; IP publique du serveur NS
www     IN  A   XXX.XXX.XXX.XXX   ; Site web
test    IN  A   XXX.XXX.XXX.XXX   ; Enregistrement de test
</code></pre>
<hr>
<h2>Commandes utiles</h2>
<pre><code class="language-bash"># Build l'image BIND custom
docker build -t bind-custom .

# Démarrer le conteneur
docker compose up -d

# Redémarrer après modification de la zone
docker compose restart

# Tester la résolution
dig @127.0.0.1 XXXX.l2-1.ephec-ti.be
dig @127.0.0.1 www.XXXX.l2-1.ephec-ti.be

# Vérifier DNSSEC
dig @127.0.0.1 XXXX.l2-1.ephec-ti.be DNSKEY
dig @127.0.0.1 XXXX.l2-1.ephec-ti.be +dnssec

# Voir les logs
docker logs dns-prod
</code></pre>
<hr>
<h2>DNSSEC</h2>
<p>DNSSEC est activé automatiquement via <code>inline-signing yes</code> et <code>dnssec-policy default</code>. BIND génère et renouvelle les clés tout seul.</p>
<pre><code class="language-bash"># Récupérer le DS record à ajouter dans la zone parente
dig @127.0.0.1 XXXX.l2-1.ephec-ti.be DS
</code></pre>
<p>Ajouter dans la zone parente :</p>
<pre><code class="language-dns">XXXX    IN  DS  XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
</code></pre>
<hr>
<h2>Dépannage</h2>

Problème | Cause | Solution
-- | -- | --
Port 53 déjà utilisé | systemd-resolved actif | systemctl disable --now systemd-resolved
Image introuvable | Image non buildée | docker build -t bind-custom .
Zone non rechargée | Serial non incrémenté | Incrémenter le serial + docker compose restart
NXDOMAIN | Zone pas rechargée | docker compose restart

</body></html>