Asennusohjeet ovat CentOS 6.4 Linux jakelulle. Kattavat asennusohjeet löytyvät [Red Hat:in sivuilta](https://access.redhat.com/site/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Installation_Guide/index.html). Suosittelemme, että asennus tehdään käyttäen 64-bittistä netinstall [asennusmediaa](http://www.nic.funet.fi/pub/Linux/INSTALL/Centos/6.4/isos/x86_64/) ja minimiasennusta.

---

**HUOM!** Varmista, että home -partitiolla on tarpeeksi tilaa backupeille.

---

Kun installointi on valmis kirjaudutaan roottina sisään.

Asennetaan EPEL-yum-repo (Extra Packages for Enterprise Linux)

    yum install wget
    wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    rpm -ivh epel-release-6-8.noarch.rpm

Asennuksen jälkeen päivitetään koko järjestelmä

    yum update

Asennetaan tarvittavat paketit

    yum install nano ntp ntpdate ntsysv openssh-clients prelink rdate rsync system-config-firewall-tui \
    system-config-network-tui tmpwatch traceroute unzip wget yum-plugin-security yum-utils zip sendmail \
    crontabs httpd mod_ssl php php-mysql php-gd php-pear php-mbstring php-xml php-soap mysql \
    mysql-server mysqltuner perl ImageMagick barcode a2ps sendmail-cf denyhosts cups git pbzip2 ncftp \
    system-config-printer xorg-x11-xauth php-ZendFramework-Pdf ncftp mcrypt ghostscript s3cmd

Laitetaan oikea Timezone koneelle

    cp /usr/share/zoneinfo/Europe/Helsinki /etc/localtime

Jos käytössä on Windowsjako-tulostimia, niin tarvitsemme myös Samba paketit

    yum install samba samba-client

Jos käytössä on Pupesoftin laajennettu logostiikkaprosessi, niin tarvitsemme myös seuraavat paketit/laajennukset:

    yum install php-devel gcc make
    pecl channel-update pecl.php.net
    pecl install stats
    Lisätään rivi "extension=stats.so" php.ini tiedostoon

Palvelut tulee laittaa käynnistymään automaattisesi koneen bootin yhteydessä. Niitä voi käydä ruksailemassa `ntsysv` -ohjelmalla. Fedora oletukset tulee jättää päälle, lisäksi pitää varmistaa, että seuraavat palvelut on päällä:

    cups
    denyhosts
    httpd
    mysqld
    sshd

Seuraavaksi konfiguroidaan palomuuri.

    system-config-firewall-tui

Huolehdi että Firewall on enabled. Tämän jälkeen valitse Customize. Seuraavat palvelut tulee jättää päälle:

    SSH
    Secure WWW (HTTPS)
    WWW (HTTP)

Tämän jälkeen paina Forward ja Close. Hyväksy ja tallenna muutokset.

Parannetaan koneen turvallisuutta, tehdään sshers ja sudoers groupit

    groupadd sshers
    groupadd sudoers

Editoidaan tiedostoa sshd_config

    nano /etc/ssh/sshd_config

Sallitaan kirjautuminen vain valikoiduille käyttäjille (group sshers). Kirjoita viimeiselle tyhjälle riville:

    AllowGroups sshers

Editoidaan tiedostoa sudoers

    nano /etc/sudoers

Sallitaan sudo vain valikoiduille käyttäjille (group sudoers). Kirjoita viimeiselle tyhjälle riville:

    # Allow members of group sudoers to execute any command
    %sudoers ALL=(ALL) ALL

Poistetaan selinux käytöstä, varmistetaan että SELINUX rivillä lukee `SELINUX=disabled`

    nano /etc/sysconfig/selinux

Muutetaan hieman httpd.conf-tiedoston parametrejä Pupesoftin käyttöä varten:

    nano /etc/httpd/conf/httpd.conf

Etsitään sieltä segmentti `<Directory "/var/www/html">` ja sen alta rivi `AllowOverride None` ja muutetaan se muotoon:

    AllowOverride Options

Seuraavaksi etsitään segmentti `<Location /server-status>`, poistetaan se kommenteista ja lisätään `Allow from` kohtaan halutut palvelimet. Voidaan myös poistaa kommentti riviltä `ExtendedStatus On` jos halutaan tarkempi statusraportti.

    Allow from 82.181.128.118

MySQL kannattaa optimoida omaan käyttöön. Tähän voi käyttää esimerkiksi Fedoran mukana olevaa `mysqltuner` -ohjelmaa. Parametrit muutetaan my.cnf tiedostoon:

    nano /etc/my.cnf

Parametrit kannattaa säätää oman tarpeen mukaan. Tässä yksi esimerkki, joka käyttää maksimissaan ~2GB muistia:

    [mysqld]
    default-storage-engine       = myisam
    innodb                       = off
    socket                       = /var/lib/mysql/mysql.sock
    log-bin                      = /var/lib/mysql/mysql-bin
    datadir                      = /var/lib/mysql
    expire_logs_days             = 7
    server-id                    = 1
    max_connections              = 30
    wait_timeout                 = 600
    interactive_timeout          = 600
    key_buffer                   = 500M
    max_allowed_packet           = 20M
    group_concat_max_len         = 100000
    table_cache                  = 1536
    sort_buffer_size             = 4M
    read_buffer_size             = 4M
    read_rnd_buffer_size         = 2M
    myisam_sort_buffer_size      = 64M
    thread_cache_size            = 16
    thread_concurrency           = 4
    open_files_limit             = 4096
    join_buffer_size             = 3M
    tmp_table_size               = 64M
    max_heap_table_size          = 64M
    query_cache_size             = 256M
    query_cache_limit            = 2M
    slow_query_log               = 1
    slow_query_log_file          = /var/lib/mysql/mysqld-slow.log
    long_query_time              = 2
    query_cache_wlock_invalidate = TRUE
    default_week_format          = 3
    binlog-ignore-db             = pupesoft_temporary

Järjestelmän root-käyttäjän viestit kannattaa ohjata omaan sähköpostiosoitteeseen. Ensimmäiselle riville kirjoitetaan sähköpostiosoite jonne viestit halutaan.

    nano /root/.forward

Denyhostsin varoitukset kannattanee disabloida, niitä voi tulla paljon. Editoidaan denyhosts.conf tiedostoa. Etsitään rivi: `ADMIN_EMAIL = root` ja lisätään rivin alkuun #-merkki.

    nano /etc/denyhosts.conf

Jos halutaan whitelistata jotain palvelimia Denyhosts ohjelmalta, voidaan antaa komento.

    echo "82.181.128.118" >> /var/lib/denyhosts/allowed-hosts
    service denyhosts restart

Konfiguroidaan palvelin sähköpostien lähetystä varten. Lisätään aluksi palvelimen hostname hosts-tiedoston alkuun, ensimmäiselle riville 127.0.0.1 -osoitteen jälkeen.

    nano /etc/hosts

Varmistetaan, että sama hostname on palvelimella asetettuna

    nano /etc/sysconfig/network

Lisätään apache käyttäjä luotetuksi lähettäjäksi, lisäämällä se trusted-users tiedostoon

    nano /etc/mail/trusted-users

Päivitetään sendmail.mc tiedostoon oikea smtp-palvelin

    nano /etc/mail/sendmail.mc

Etsitään tiedostosta rivi: `dnl define('SMART_HOST', 'smtp.your.provider')dnl` ja poistetaan alusta kommenttimerkki sekä muutetaan riville oman operaattorin SMTP palvelimen tiedot. Jolloin rivi näyttää esimerkiksi tältä:

    define(`SMART_HOST', `smtp.welho.com')dnl

Sen jälkeen päivitetään mail-palvelimen configuraatiot ajamalla komento:

    /etc/mail/make
    service sendmail restart

Käynnistetään MySQL ja tehdään siitä tietoturvallinen. Vastataan kaikkiin kysymyksiin Yes ja syötetään haluttu MySQL root käyttäjän salasana.

    service mysqld start
    mysql_secure_installation

Kirjaudutaan MySQL:lään sisään, annetaan seuraavat komennot:

    mysql -u root -p mysql
    create database pupesoft default character set latin1;
    grant all on pupesoft.* to 'pupesoft'@'localhost' identified by 'salasana';
    grant reload, replication client on *.* to 'pupesoft'@'localhost' identified by 'salasana';
    flush privileges;
    exit

Asennetaan Excel-kirjasto. Pupesoft käyttää Excel-tiedostojen luontiin ja lukemiseen [PHPExcel](http://www.phpexcel.net/) kirjastoa.

(Vanhat [Spreadsheet\_Excel\_Writer](http://pear.php.net/package/Spreadsheet_Excel_Writer)- ja [OLE](http://pear.php.net/package/OLE)-kirjastot ovat myös toistaiseksi käytössä.)

Kirjastot asennetaan pear ohjelman avulla:

    pear channel-discover pear.pearplex.net
    pear install pearplex/PHPExcel

    pear config-set preferred_state beta
    pear install OLE-1.0.0RC1
    pear install Spreadsheet_Excel_Writer
    pear config-set preferred_state stable

Seuraavaksi tehdään cron-ajastukset. Suosittelemme, että ajastukset laitetaan käynnistymään klo 23:00. Avataan crontab-tiedosto komentorivillä

    nano /etc/crontab

Kirjoita seuraavat rivit crontab-tiedoston loppuun:

    01 * * * * root run-parts /etc/cron.hourly
    00 23 * * * root run-parts /etc/cron.daily
    22 4 * * 0 root run-parts /etc/cron.weekly
    42 4 1 * * root run-parts /etc/cron.monthly

Anacron poistetaan käytöstä siten, että /etc/anacrontab tiedostosta poistetaan kaikki jobit ja poistetaan anacronin käyttämät tiedostot:

    nano /etc/anacrontab
    echo -n > /etc/cron.hourly/0anacron
    echo -n > /etc/cron.d/0hourly
    echo -n > /etc/cron.d/anacron

Nyt olemme saaneet LAMP ympäristön onnistuneesti asennettua!

## [Pupesoft](#pupesoft)

Tehdään asennukselle oma käyttäjä devlab ja lisätään se sshers ja sudoers grouppeihin. Tehdään asennus kuitekin loppuun root-käyttäjällä.

    useradd devlab
    passwd devlab
    usermod -a -G sshers,sudoers devlab

Haetaan uusin versio Pupesoftista. Komentoriviltä:

    git clone git://github.com/devlab-oy/pupesoft.git /var/www/html/pupesoft/

Haetaan referenssitietokanta sekä alkudata:

    wget -q http://api.devlab.fi/referenssitietokantakuvaus.sql http://api.devlab.fi/referenssidata.sql

Alkudata luo sinulle demo-yrityksen. Mikäli haluat muuttaa yrityksen tunnusta alkudatasta onnistuu se helposti sed-komennolla komentoriviltä:

    sed -i "s|'demo'|'joni'|g" referenssidata.sql

Luetaan tietokannan kuvaus sekä alkudata sisään tietokantaan:

    mysql -u kayttajanimi --password=salasana pupesoft < referenssitietokantakuvaus.sql
    mysql -u kayttajanimi --password=salasana pupesoft < referenssidata.sql

Lopuksi luodaan ohjelman vaatima salasanatiedosto:

    nano /var/www/html/pupesoft/inc/salasanat.php

Kopioi seuraava teksti salasanat.php tiedostoon ja anna muuttujille asennukseesi sopivat arvot. (Huomaa, että palvelinpolussa pitää olla viimeinen kauttaviiva, jotta homma toimii!)

    <?php

    date_default_timezone_set('Europe/Helsinki');

    $dbhost     = 'mysqlpalvelin';
    $dbuser     = 'mysqlkayttaja';
    $dbpass     = 'mysqlsalasana';
    $dbkanta    = 'pupesoft';

    $palvelin = 'http://www.palvelin.com/pupesoft/';

    if (isset($_SERVER['SERVER_PORT']) and $_SERVER['SERVER_PORT'] == '443') {
      $palvelin = 'https://www.palvelin.com/pupesoft/';
    }

Mikäli haluat, että Pupen temporary tablet luodaan omaan tietokantaan, niin määrittele myös nämä salasanat.php:seen: (Huomioi, että binlog-ignore-db parametriin ja $tempdbkanta kohtaan määritellään sama arvo)

    $tempdbhost     = 'mysqltemppalvelin';
    $tempdbuser     = 'mysqltempkayttaja';
    $tempdbpass     = 'mysqltempsalasana';
    $tempdbkanta    = 'pupesoft_temporary';

Hoidetaan tiedostojen oikeudet kuntoon:

    chown -R devlab:apache /var/www/html/pupesoft
    chmod -R 750 /var/www/html/pupesoft
    chmod -R 770 /var/www/html/pupesoft/dataout /var/www/html/pupesoft/datain

Laitetaan Pupen ajastetut toiminnot päälle. Kopioidaan pupesoft.sh tiedosto cron.daily-hakemistoon ja annetaan sille execute oikeudet. Tehdään backup ja verkkolasku dirikka. Sitten muokataan tiedostoa:

    cp /var/www/html/pupesoft/pupesoft.sh /etc/cron.daily
    chown root:root /etc/cron.daily/pupesoft.sh
    chmod 700 /etc/cron.daily/pupesoft.sh

    mkdir -p /home/devlab/backup/yhtio-backup
    chown -R devlab:devlab /home/devlab
    chmod -R 700 /home/devlab

    mkdir -p /home/verkkolaskut/ok /home/verkkolaskut/orig /home/verkkolaskut/error /home/verkkolaskut/reject
    chown -R root:apache /home/verkkolaskut
    chmod -R 770 /home/verkkolaskut

    nano /etc/cron.daily/pupesoft.sh

Tarkista, että seuraavien muuttujien arvot ovat oikein:

    # Pupesoft asennuksen tiedot
    POLKU="/var/www/html/pupesoft/"
    YHTIO="demo"

    # Pupesoft varmistuksen tiedot
    BACKUPDIR="/home/devlab/backup/yhtio-backup"
    BACKUPDB="pupesoft"
    BACKUPUSER="pupe"
    BACKUPPASS="pupe1"
    BACKUPSAVEDAYS="30"

Asennus on valmis!

Pääset sisään järjestelmään sisään osoitteesta **http://www.palvelin.com/pupesoft** käyttäjätunnuksella **admin**. Salasana on **1234**.

## [Pupesoftin päivitys](#pupesoftin-paivitys)

Pupesoftin voit päivittää uusimpaan versioon komentoriviltä:

    bash /var/www/html/pupesoft/svn-pupeen.sh

## [Apache SSL asennus](#apache-ssl-asennus)

Siirretään sertifikaattitiedostot SCP:llä palvelimelle:

    scp devlab.fi.crt devlab.fi.key gd_bundle.crt user@palvelin.com:

Tehdään sertifikaattitiedostoille hakemisto ja laitetaan sen oikeudet

    mkdir /etc/godaddy
    mv devlab.fi.crt devlab.fi.key gd_bundle.crt /etc/godaddy/
    chown root: /etc/godaddy/*
    chmod 600 /etc/godaddy/*

Editoidaan ssl.conf

    nano /etc/httpd/conf.d/ssl.conf

Muokataan seuraavat rivit

    SSLCertificateFile     /etc/godaddy/devlab.fi.crt
    SSLCertificateKeyFile  /etc/godaddy/devlab.fi.key
    SSLCACertificateFile   /etc/godaddy/gd_bundle.crt

Kommentoidaan seuraavat rivit jos ne löytyy

    SSLProtocol
    SSLCipherSuite
    SSLHonorCipherOrder
    SSLInsecureRenegotiation

Lisätään tiedoston loppuun, `</VirtualHost>` rivin jälkeen, seuraavat rivit

    SSLProtocol -ALL +SSLv3 +TLSv1
    SSLCipherSuite ALL:!ADH:!NULL:!EXP:!SSLv2:!LOW:!MEDIUM:RC4+RSA:+HIGH
    SSLHonorCipherOrder On
    SSLInsecureRenegotiation off
    # SSLCompression off    # Tämä tulee uncommentoida jos käytössä on Apache 2.2.24 tai uudempi

Varmista vielä, että kaikki näyttää hyvältä

    egrep "SSLCertificateFile|SSLCertificateKeyFile|SSLCACertificateFile|SSLProtocol|SSLCipherSuite|SSLHonorCipherOrder|SSLInsecureRenegotiation" /etc/httpd/conf.d/ssl.conf

Editoidaan httpd.conf

    nano /etc/httpd/conf/httpd.conf

Lisätään Virtual hostit filen loppuun

    NameVirtualHost 10.0.0.26:80
    NameVirtualHost 10.0.0.26:443

    <VirtualHost 10.0.0.26:443>
        SSLEngine on
        ServerName palvelin.devlab.fi
        DocumentRoot /var/www/html/pupesoft
        CustomLog    /var/log/httpd/pupesoft_access_log combined
        ErrorLog     /var/log/httpd/pupesoft_error_log

        SSLCertificateFile      /etc/godaddy/devlab.fi.crt
        SSLCertificateKeyFile   /etc/godaddy/devlab.fi.key
        SSLCertificateChainFile /etc/godaddy/gd_bundle.crt

        <Directory "/var/www/html/pupesoft">
            AuthName Pupesoft
            AuthType Basic
            AuthUserFile /var/www/users
            Require valid-user
            Order allow,deny
            Allow from 10.0.0
            Allow from 82.181.128.118
            Satisfy any
        </Directory>
    </VirtualHost>

    <VirtualHost 10.0.0.26:80>
        ServerName 10.0.0.26.2
        DocumentRoot /var/www/html/pupesoft
        CustomLog    /var/log/httpd/pupesoft_access_log combined
        ErrorLog     /var/log/httpd/pupesoft_error_log
    </VirtualHost>

Tehdään käyttäjätunnus palvelimelle

    openssl rand -base64 21                    # generoidaan hyvä salasana
    htpasswd -c /var/www/users käyttäjätunnus

Käynnitestetään apache uudestaan

    service httpd restart

## [MySQL Replikoinnin Asennus](#mysql-replikoinnin-asennus)

Aluksi asenna Slave-koneeseen sama MySQL versio kuin Master-koneessa.

Sammuta Master-koneen MySQL komentoriviltä:

    service mysqld stop

Lisää Master-koneen /etc/my.cnf tiedostoon seuraavat rivit [mysqld] -osion alle:

    log-bin
    server-id = 1

Tee Slave-koneelle Pupesoft-tietokanta:

    create database pupesoft

Sammuta Slave-koneen MySQL komentoriviltä:

    service mysqld stop

Lisää Slave-koneen /etc/my.cnf tiedostoon seuraavat rivit [mysqld] -osion alle:

    log-bin
    server-id = 2
    replicate-do-db=pupesoft
    replicate-wild-ignore-table=pupesoft.temporary_%

Starttaa Master-koneen MySQL ja anna käyttöoikeudet Slave-koneelle. Korvaa käyttäjä, salasana ja hostname sopivilla arvoilla.

    grant replication slave on *.* to 'kayttaja'@'slave_hostname' identified by 'salasana';

Oikeudet otetaan käyttöön Master-koneella komennolla:

    flush privileges;

Lukitaan Master tietokanta, jotta saadaan tietokanta kopioitua:

    flush tables with read lock;

Kopioidaan Master-koneen tietokanta Slave-koneelle käyttäen scp komentoa:

    scp /var/lib/mysql/pupesoft/* root@slave:/var/lib/mysql/pupesoft

Katsotaan Master-tietokannan tila:

    show master status;

Tästä pitää ottaa talteen tiedostonimi sekä tietokannan positio. esim; tiedosto: master-bin.006 ja positio: 96150

Vapautetaan Masteri-tietokannat

    unlock tables;

Muuta Slave-tietokannan oikeudet oikeiksi:

    chown mysql: /var/lib/mysql/pupesoft/*

Starttaa Slave-koneen MySQL:

    service mysqld start

Anna Slave-koneelle seuraava MySQL käsky, johon tulee Master-koneen osoite, aikeisemmin tekemäsi käyttäjän tiedot sekä MASTER\_LOG\_FILE:n arvo korvataan tiedostonimellä ja MASTER\_LOG\_POS:n arvo korvataan positiolla:

    change master to MASTER_HOST='master_hostname', MASTER_USER='kayttaja', MASTER_PASSWORD='salasana', MASTER_LOG_FILE='master-bin.006', MASTER_LOG_POS=96150;

Sen jälkeen käynnistetään Slave komennolla:

    start slave;

Luodaan tarvittavat käyttöoikeudet, jotta Pupesta voi tehdä selectejä slave-kantaan:

    grant select on pupesoft.* to 'pupesoft_slave'@'pupe_hostname' identified by 'salasana';
    grant replication client on *.* to 'pupesoft_slave'@'pupe_hostname' identified by 'salasana';

## [GNUPG salauksen asentaminen](#gnupg-salauksen-asentaminen)

**HUOM! GNUPG-ohjelmisto tarvitaan vain, jos aiot käyttää tullin sähköistä ASCII-instrastat palvelua.**

Aluksi hommataan vastaanottajan public-key. Tässä tapauksessa ascii muotoinen tekstitiedosto testkey.ascii ja key.ascii.

    wget http://api.devlab.fi/testkey.ascii
    wget http://api.devlab.fi/key.ascii

Importataan avain keyringiin kirjoittamalla roottina:

    gpg --import testkey.ascii

Tämän komennon palautuksesta pitää ottaa talteen public keyn nimi "-merkkien välistä. Sen avulla enkoodataan viestit. Sitten pitää alkaa luottamaan tähän avaimeen, että joka kerta ei varoitella asiasta. Roottina kirjoitetaan:

    gpg --edit-key "pgp-testkey Customs Finland <test.ascii.intra@tulli.fi>"

    Command> trust

    1 = Don't know
    2 = I do NOT trust
    3 = I trust marginally
    4 = I trust fully
    5 = I trust ultimately
    m = back to the main menu

    Your decision? 5
    Do you really want to set this key to ultimate trust? yes

    Command> quit

Sitten ollaan valmiita enkoodaamaan viestejä, toiminnallisuus kannattaa testata enkoodaamalla joku testifile.txt promptilta:

    gpg -e -r "pgp-testkey Customs Finland <test.ascii.intra@tulli.fi>" testifile.txt

Varmistetaan, että onnistui

    [root@devlab root]# ls -la testifile.txt.gpg
    -rw-r--r--        1 root         root                    571 Jul    1 09:00 testifile.txt.gpg
    [root@devlab root]#

Sen jälkeen pitää muokata vähän tämän dirikan oikeuksia, että voidaan käyttää avaimia PHP:stä. Eli roottina:

    cd /root
    chmod o+x .
    chmod 777 .gnupg
    cd .gnupg
    chmod 666 trustdb.gpg
    chmod 604 secring.gpg
    chmod 604 random_seed
    chmod 644 pubring.gpg
