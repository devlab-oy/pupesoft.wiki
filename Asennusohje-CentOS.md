## HUOM: Nämä ohjeet ovat vielä keskeseräiset!

Asennusohjeet ovat CentOS 6.2 Linux jakelulle. Kattavat asennusohjeet löytyvät [CentOS](http://www.centos.org/docs/5/html/5.2/Installation_Guide/) sivuilta. Suosittelemme, että palvelimelle asennetaan ainoastaan käyttöjärjestelmän Minimal-paketti.

Kun installointi on valmis kirjaudutaan roottina sisään.

Asennetaan EPEL-yum-repo (Extra Packages for Enterprise Linux)

	wget http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-5.noarch.rpm
	rpm -ivh epel-release-6-5.noarch.rpm

Asennuksen jälkeen suosittelemme koko järjestelmän päivittämistä

	yum update

Asennetaan tarvittavat paketit

	yum install nano ntp ntpdate ntsysv openssh-clients prelink rdate rsync \
	system-config-firewall-tui system-config-network-tui tmpwatch traceroute \ 
	unzip wget yum-plugin-security yum-utils zip sendmail

Tämän jälkeen asennetaan LAMP platformi sekä muut tarvittavati/hyödylliset sovellukset palvelimellesi

	yum install httpd mod_ssl php php-mysql php-gd php-pear php-mbstring php-xml php-soap \
	mysql mysql-server mysqltuner perl ImageMagick barcode a2ps sendmail-cf \
	denyhosts cups git pbzip2 ncftp system-config-printer \
	xorg-x11-xauth php-ZendFramework-Pdf ncftp mcrypt ghostscript

Nämä paketit puuttuu vielä

	No package gnumeric available.

Jos käytössä on Windowsjako-tulostimia, niin tarvitsemme myös Samba paketit

	yum install samba samba-client

Jos käytössä on Pupesoftin laajennettu logostiikkaprosessi, niin tarvitsemme myös seuraavat paketit/laajennukset:

	yum install php-devel gcc make
	pecl channel-update pecl.php.net
	pecl install stats
	Lisätään rivi "extension=stats.so" php.ini tiedostoon
