Asennusohjeet ovat CentOS 6.5 Linux jakelulle. Kattavat asennusohjeet löytyvät [Red Hat:in sivuilta](https://access.redhat.com/site/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Installation_Guide/index.html). Suosittelemme, että asennus tehdään käyttäen 64-bittistä netinstall [asennusmediaa](http://www.nic.funet.fi/pub/Linux/INSTALL/Centos/6.5/isos/x86_64/) ja minimiasennusta.

---

**HUOM!** Varmista, että home -partitiolla on tarpeeksi tilaa backupeille.

---

Kun installointi on valmis kirjaudutaan roottina sisään.

Asennetaan EPEL-yum-repo (Extra Packages for Enterprise Linux)

    yum install -y wget
    wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    rpm -ivh epel-release-6-8.noarch.rpm
    rm -f epel-release-6-8.noarch.rpm

Asennuksen jälkeen päivitetään koko järjestelmä

    yum update -y

Asennetaan tarvittavat paketit

    yum install -y nano ntp ntpdate ntsysv openssh-clients prelink rdate \
    rsync system-config-firewall-tui system-config-network-tui tmpwatch \
    traceroute unzip wget yum-plugin-security yum-utils zip sendmail \
    crontabs httpd mod_ssl php php-mysql php-gd php-pear php-mbstring \
    php-xml php-soap mysql man mysql-server mysqltuner perl ImageMagick \
    barcode a2ps sendmail-cf denyhosts cups git pbzip2 ncftp \
    system-config-printer xorg-x11-xauth php-ZendFramework-Pdf \
    ncftp mcrypt php-mcrypt ghostscript s3cmd php-devel gcc make \
    recode foomatic hpijs hplip ruby rubygems ruby-devel apr-devel \
    apr-util-devel curl-devel gcc gcc-c++ git httpd-devel \
    ImageMagick-devel libxml2-devel libxslt-devel memcached mysql-devel \
    openssl-devel python-devel readline-devel sqlite-devel redis

Laitetaan oikea Timezone koneelle

    cp /usr/share/zoneinfo/Europe/Helsinki /etc/localtime

Jos käytössä on Windowsjako-tulostimia, niin tarvitsemme myös Samba paketit

    yum install -y samba samba-client

Asennetaan PHP stats -kirjasto.

    pecl channel-update pecl.php.net
    pecl install stats
    echo "extension=stats.so" > /etc/php.d/stats.ini

Asennetaan prawn -kirjato.

    gem update -d --system
    gem update -N
    gem install -N json
    gem install -N -v 0.12.0 prawn

Tarvittavat palvelut tulee laittaa käynnistymään automaattisesi koneen bootin yhteydessä:

    chkconfig cups on
    chkconfig denyhosts on
    chkconfig httpd on
    chkconfig mysqld on
    chkconfig sshd on
    chkconfig redis on
    chkconfig memcached on

Seuraavaksi konfiguroidaan palomuuri.

    system-config-firewall-tui

Huolehdi että Firewall on enabled. Tämän jälkeen valitse Customize. Seuraavat palvelut tulee jättää päälle:

    SSH
    Secure WWW (HTTPS)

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

Poistetaan selinux käytöstä, varmistetaan että SELINUX rivillä lukee `SELINUX=disabled`. Jos SELINUX ei ollut disabled, boottaa kone kun olet disabloinut SELINUXin.

    nano /etc/sysconfig/selinux

MySQL kannattaa optimoida omaan käyttöön. Tähän voi käyttää esimerkiksi Fedoran mukana olevaa `mysqltuner` -ohjelmaa. Parametrit muutetaan my.cnf tiedostoon:

    nano /etc/my.cnf

Parametrit kannattaa säätää oman tarpeen mukaan. MySQL muistinkäyttö:

* per_thread = (read_buffer_size + read_rnd_buffer_size + sort_buffer_size + thread_stack + join_buffer_size) * max_connections
* server_buffers = key_buffer_size + query_cache_size + max_tmp_table_size +  innodb_buffer_pool_size + innodb_additional_mem_pool_size + innodb_log_buffer_size
* total_possible_used_memory = server_buffers + per_thread

MyISAM indeksit tulisi mahtua muistiin, joten aseta riittävä arvo `key_buffer_size` -parametrille. Tällä kyselyllä saa sopivan arvon perustuen indeksien tämänhetkiseen kokoon:

```sql
SELECT
concat(ceil(sum(index_length) * 1.10 / 1024 / 1024), 'M')
as 'key_buffer_size'
FROM information_schema.tables
WHERE table_schema not in ('information_schema', 'performance_schema')
AND engine = 'myisam';
```

Jos käytössä on InnoDB kantoja, tulisi data + indeksit mahtua `innodb_buffer_pool_size` -pooliin. Tällä kyselyllä saa sopivan arvon perustuen tietokannan tämänhetkiseen kokoon:

```sql
SELECT concat(ceil(sum(data_length + index_length) * 1.10 / 1024 / 1024), 'M')
as 'innodb_buffer_pool_size'
FROM information_schema.tables
WHERE table_schema not in ('information_schema', 'performance_schema')
AND engine = 'innodb';
```

Tässä yksi esimerkki, joka käyttää vain MyISAM engineä ja maksimissaan ~2GB muistia:

    [mysqld]
    default-storage-engine       = myisam
    innodb                       = off

    server-id                    = 1

    datadir                      = /var/lib/mysql
    socket                       = /var/lib/mysql/mysql.sock
    log-bin                      = /var/lib/mysql/mysql-bin
    relay-log                    = /var/lib/mysql/mysql-relay-bin
    log-error                    = /var/lib/mysql/mysqld-error.log

    # Server variables
    binlog-ignore-db             = pupesoft_temporary
    default_week_format          = 3
    expire_logs_days             = 7
    group_concat_max_len         = 100000
    interactive_timeout          = 600
    max_allowed_packet           = 20M
    max_heap_table_size          = 64M
    myisam_sort_buffer_size      = 64M
    open_files_limit             = 4096
    query_cache_limit            = 2M
    query_cache_wlock_invalidate = TRUE
    symbolic-links               = 0
    table_cache                  = 1536
    thread_cache_size            = 16
    tmp_table_size               = 64M
    wait_timeout                 = 600

    # Slow log
    slow_query_log               = 1
    long_query_time              = 2
    slow_query_log_file          = /var/lib/mysql/mysqld-slow.log

    # Per thread buffers
    max_connections              = 30
    join_buffer_size             = 3M
    read_buffer_size             = 4M
    read_rnd_buffer_size         = 2M
    sort_buffer_size             = 4M

    # Server buffers
    key_buffer_size              = 500M
    query_cache_size             = 256M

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

Kirjaudutaan MySQL:ään sisään

    mysql -u root -p mysql

Annetaan seuraavat komennot

```sql
create database pupesoft default character set latin1;
grant all on pupesoft.* to 'pupesoft'@'localhost' identified by 'salasana';
grant reload, replication client on *.* to 'pupesoft'@'localhost' identified by 'salasana';
flush privileges;
exit
```

Asennetaan Excel-kirjasto. Pupesoft käyttää Excel-tiedostojen luontiin ja lukemiseen [PHPExcel](http://www.phpexcel.net/) kirjastoa.

    git clone https://github.com/PHPOffice/PHPExcel.git /usr/share/php/PHPExcel
    cd /usr/share/php/PHPExcel
    git checkout tags/1.7.9
    cd

(Vanhat [Spreadsheet\_Excel\_Writer](http://pear.php.net/package/Spreadsheet_Excel_Writer)- ja [OLE](http://pear.php.net/package/OLE)-kirjastot ovat myös toistaiseksi käytössä.)

Kirjastot asennetaan pear ohjelman avulla:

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

**HUOM! Kirjaudu sisään devlab -käyttäjänä.**

Asennetaan rbenv:

    git clone https://github.com/sstephenson/rbenv.git /home/devlab/.rbenv
    git clone https://github.com/sstephenson/ruby-build.git /home/devlab/.rbenv/plugins/ruby-build
    curl --silent -L https://raw.githubusercontent.com/jonikanerva/dotfiles/master/devlab-rails.sh | bash

Asennetaan ruby:

    source ~/.bash_profile
    rbenv install 2.1.1
    rbenv global 2.1.1

Asennetaan rails + bundler (vastaa gem update kyselyihin Yes):

    source ~/.bash_profile
    gem update --system
    gem update
    gem cleanup
    gem install rails bundler
    rbenv rehash

Asennetaan passenger:

    gem install passenger -v 4.0.38
    rbenv rehash
    passenger-install-apache2-module --languages 'ruby' --auto

**HUOM! Kirjaudu sisään root -käyttäjänä.**

Tehdään passenger.conf tiedosto:

    nano /etc/httpd/conf.d/passenger.conf

Laitetaan tiedostoon tiedot (jotka lukee passenger-install-apache2-module komennon lopuksi):

    LoadModule passenger_module /home/devlab/.rbenv/versions/2.1.1/lib/ruby/gems/2.1.0/gems/passenger-4.0.38/buildout/apache2/mod_passenger.so
    <IfModule mod_passenger.c>
      PassengerRoot /home/devlab/.rbenv/versions/2.1.1/lib/ruby/gems/2.1.0/gems/passenger-4.0.38
      PassengerDefaultRuby /home/devlab/.rbenv/versions/2.1.1/bin/ruby
    </IfModule>

Nyt olemme saaneet ympäristön onnistuneesti asennettua!

## [Pupesoft](#pupesoft)

**HUOM! Kirjaudu sisään root -käyttäjänä.**

Tehdään asennukselle oma käyttäjä devlab ja lisätään se sshers ja sudoers grouppeihin. Tehdään asennus kuitekin loppuun root-käyttäjällä.

    useradd devlab
    passwd devlab
    usermod -a -G sshers,sudoers devlab

**HUOM! Kirjaudu sisään devlab -käyttäjänä.**

Haetaan uusin versio Pupesoftista. Komentoriviltä:

    git clone https://github.com/devlab-oy/pupesoft.git /home/devlab/pupesoft/
    git clone https://github.com/devlab-oy/pupenext.git /home/devlab/pupenext/
    ln -s /home/devlab/pupenext/public /home/devlab/pupesoft/pupenext

Haetaan referenssitietokanta sekä alkudata:

    curl -O http://api.devlab.fi/referenssitietokantakuvaus.sql -O http://api.devlab.fi/referenssidata.sql

Alkudata luo sinulle demo-yrityksen. Mikäli haluat muuttaa yrityksen tunnusta alkudatasta onnistuu se helposti sed-komennolla komentoriviltä:

    sed -i "s|'demo'|'joni'|g" referenssidata.sql

Luetaan tietokannan kuvaus sekä alkudata sisään tietokantaan:

    mysql -u kayttajanimi --password=salasana pupesoft < referenssitietokantakuvaus.sql
    mysql -u kayttajanimi --password=salasana pupesoft < referenssidata.sql

Luodaan ohjelman vaatima salasanatiedosto:

    nano /home/devlab/pupesoft/inc/salasanat.php

Kopioi seuraava teksti salasanat.php tiedostoon ja anna muuttujille asennukseesi sopivat arvot.

```php
<?php

date_default_timezone_set('Europe/Helsinki');

$dbhost  = 'mysqlpalvelin';
$dbuser  = 'mysqlkayttaja';
$dbpass  = 'mysqlsalasana';
$dbkanta = 'pupesoft';

$palvelin = 'http://www.palvelin.com/pupesoft/';

if (isset($_SERVER['SERVER_PORT']) and $_SERVER['SERVER_PORT'] == '443') {
  $palvelin = 'https://www.palvelin.com/pupesoft/';
}
```

Mikäli haluat, että Pupen temporary tablet luodaan omaan tietokantaan, niin määrittele myös nämä salasanat.php:seen: (Huomioi, että binlog-ignore-db parametriin ja $tempdbkanta kohtaan määritellään sama arvo)

```php
$tempdbhost  = 'mysqltemppalvelin';
$tempdbuser  = 'mysqltempkayttaja';
$tempdbpass  = 'mysqltempsalasana';
$tempdbkanta = 'pupesoft_temporary';
```

Generoidaan ohjalmen vaatima secret 'salt', kopioi se clipboardiisi:

    ruby -e "require 'securerandom'; puts SecureRandom.hex 64"

Luodaan ohjelman vaatima envinronment tiedosto:

    nano /home/devlab/pupenext/.env

Kopioi seuraava teksti .env tiedostoon ja anna muuttujille asennukseesi sopivat arvot.

```ruby
# Pastea tämän muuttujan arvoksi generoimase secret 'salt'
SECRET_KEY_BASE=paste_secret_salt_here

PUPESOFT_PRODUCTION_HOSTNAME=mysqlpalvelin
PUPESOFT_PRODUCTION_USERNAME=mysqlkayttaja
PUPESOFT_PRODUCTION_PASSWORD=mysqlsalasana
PUPESOFT_PRODUCTION_DATABASE=pupesoft
```

Hoidetaan tiedostojen oikeudet kuntoon:

    chown -R devlab:apache /home/devlab/pupesoft
    chown -R devlab:devlab /home/devlab/pupenext
    chmod 701 /home/devlab
    chmod -R 750 /home/devlab/pupesoft
    chmod -R 770 /home/devlab/pupesoft/dataout /home/devlab/pupesoft/datain

Haetaan tarvittavat gemit:

    bash /home/devlab/pupenext/update.sh autopupe

**HUOM! Kirjaudu sisään root -käyttäjänä.**

Laitetaan Pupen ajastetut toiminnot päälle. Kopioidaan pupesoft.sh tiedosto cron.daily-hakemistoon ja annetaan sille execute oikeudet. Tehdään backup ja verkkolasku dirikka. Sitten muokataan tiedostoa:

    cp /home/devlab/pupesoft/pupesoft.sh /etc/cron.daily
    chown root:root /etc/cron.daily/pupesoft.sh
    chmod 700 /etc/cron.daily/pupesoft.sh

    mkdir -p /home/devlab/backup/yhtio-backup
    chown -R devlab:devlab /home/devlab/backup
    chmod -R 700 /home/devlab/backup

    mkdir -p /home/verkkolaskut/ok /home/verkkolaskut/orig /home/verkkolaskut/error /home/verkkolaskut/reject
    chown -R root:apache /home/verkkolaskut
    chmod -R 770 /home/verkkolaskut

    nano /etc/cron.daily/pupesoft.sh

Tarkista, että seuraavien muuttujien arvot ovat oikein:

```bash
# Pupesoft asennuksen tiedot
POLKU="/home/devlab/pupesoft/"
YHTIO="demo"

# Pupesoft varmistuksen tiedot
BACKUPDIR="/home/devlab/backup/yhtio-backup"
BACKUPDB="pupesoft"
BACKUPUSER="pupe"
BACKUPPASS="pupe1"
BACKUPSAVEDAYS="30"
```

Verkkolaskujen lähetys tehdään tunnin välein. Luodaan tiedosto /etc/cron.hourly-kansioon

    nano /etc/cron.hourly/verkkolasku_send.sh

ja lisätään seuraavat rivit tiedostoon:

    #!/bin/bash
    php /home/devlab/pupesoft/verkkolasku_resend.php

Lisätään Apache SSL tiedosto:

    nano /etc/httpd/conf.d/apache-ssl.conf

Laitetaan tiedostoon rivit:

```apache
SSLProtocol -ALL +SSLv3 +TLSv1
SSLCipherSuite ALL:!ADH:!NULL:!EXP:!SSLv2:!LOW:!MEDIUM:RC4+RSA:+HIGH
SSLHonorCipherOrder On
SSLInsecureRenegotiation off

# Tämä tulee uncommentoida jos käytössä on Apache 2.2.24 tai uudempi
# SSLCompression off

# Laita tähän palvelimen IP -osoite
NameVirtualHost 10.0.0.1:443
```

Lisätään Pupesoft hakemisto Apachelle:

    nano /etc/httpd/conf.d/pupesoft.conf

Laitetaan tiedostoon rivit:

```apache
# Laita tähän palvelimen IP -osoite
<VirtualHost 10.0.0.1:443>
    SSLEngine on
    # Laita tähän palvelimen domain nimi
    ServerName   palvelin.devlab.fi
    DocumentRoot /home/devlab/pupesoft
    CustomLog    /var/log/httpd/pupesoft_access_log combined
    ErrorLog     /var/log/httpd/pupesoft_error_log

    # Jos käytät omia sertifikaatteja, anna niiden tiedot kuten alla
    # SSLCertificateFile     /etc/ssl/certs/devlab.fi.crt
    # SSLCertificateKeyFile  /etc/ssl/certs/devlab.fi.key
    # SSLCACertificateFile   /etc/ssl/certs/gd_bundle.crt

    <Directory "/home/devlab/pupesoft">
        AuthName Pupesoft
        AuthType Basic
        AuthUserFile /var/www/users
        Require valid-user
        Order allow,deny
        # Laita tähän oma private verkko
        Allow from 10.0.0
        Satisfy any
    </Directory>

    # Rails aplikaatio asetukset. Näkyy osoitteessa https://palvelin.devlab.fi/pupenext

    RailsBaseURI /pupenext

    <Directory /home/devlab/pupenext/public>
      AllowOverride all
      Options -MultiViews
    </Directory>

    <Location /pupenext/assets/>
      Header unset ETag
      FileETag None
      ExpiresActive On
      ExpiresDefault "access plus 1 year"
    </Location>

</VirtualHost>
```

Tehdään käyttäjätunnus palvelimelle, käyttäjätunnus/salasana tulee antaa kun kirjaudataan Pupesoftiin private verkon ulkopuolelta.

    openssl rand -base64 21                    # generoidaan hyvä salasana
    htpasswd -c /var/www/users käyttäjätunnus

Käynnistä kone uudestaan, jotta varmistetaan, että kaikki palvelut menevät bootissa päälle.

    reboot

Asennus on valmis!

Pääset sisään järjestelmään sisään osoitteesta **https://palvelin.devlab.fi** käyttäjätunnuksella **admin**. Salasana on **1234**.

## [Pupesoftin päivitys](#pupesoftin-paivitys)

Pupesoftin voit päivittää uusimpaan versioon komentoriviltä devlab -käyttäjänä:

    bash /home/devlab/pupesoft/svn-pupeen.sh && bash /home/devlab/pupenext/update.sh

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

    server-id = 2
    replicate-do-db=pupesoft
    replicate-wild-ignore-table=pupesoft.temporary_%

Jos haluat rakentaa slave ketjuja, pitää slavella olla bin log ja sinne pitää päivittää updatet. Lisää silloin /etc/my.cnf tiedostoon myös rivit:

    log-bin
    log-slave-updates

Starttaa Master-koneen MySQL ja anna käyttöoikeudet Slave-koneelle. Korvaa käyttäjä, salasana ja hostname sopivilla arvoilla.

```sql
grant replication slave on *.* to 'kayttaja'@'slave_hostname' identified by 'salasana';
```

Oikeudet otetaan käyttöön Master-koneella komennolla:

```sql
flush privileges;
```

Lukitaan Master tietokanta, jotta saadaan tietokanta kopioitua:

```sql
flush tables with read lock;
```

Kopioidaan Master-koneen tietokanta Slave-koneelle käyttäen scp komentoa:

    scp /var/lib/mysql/pupesoft/* root@slave:/var/lib/mysql/pupesoft

Katsotaan Master-tietokannan tila:

```sql
show master status;
```

Tästä pitää ottaa talteen tiedostonimi sekä tietokannan positio. esim; tiedosto: master-bin.006 ja positio: 96150

Vapautetaan Masteri-tietokannat

```sql
unlock tables;
```

Muuta Slave-tietokannan oikeudet oikeiksi:

    chown mysql: /var/lib/mysql/pupesoft/*

Starttaa Slave-koneen MySQL:

    service mysqld start

Anna Slave-koneelle seuraava MySQL käsky, johon tulee Master-koneen osoite, aikeisemmin tekemäsi käyttäjän tiedot sekä MASTER\_LOG\_FILE:n arvo korvataan tiedostonimellä ja MASTER\_LOG\_POS:n arvo korvataan positiolla:

```sql
change master to MASTER_HOST='master_hostname', MASTER_USER='kayttaja', MASTER_PASSWORD='salasana', MASTER_LOG_FILE='master-bin.006', MASTER_LOG_POS=96150;
```

Sen jälkeen käynnistetään Slave komennolla:

```sql
start slave;
```

Luodaan tarvittavat käyttöoikeudet, jotta Pupesta voi tehdä selectejä slave-kantaan:

```sql
grant select on pupesoft.* to 'pupesoft_slave'@'pupe_hostname' identified by 'salasana';
grant replication client on *.* to 'pupesoft_slave'@'pupe_hostname' identified by 'salasana';
```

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