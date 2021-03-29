garret@ubuntu-2004-testing:~$    apt-get install -y \
>       apache2 \
>       php7.4 \
>       php7.4-mysql \
>       php-common \
>       php7.4-cli \
>       php7.4-json \
>       php7.4-common \
>       php7.4-opcache \
>       php7.4-xml \
>       php7.4-xsl \
>       php7.4-zip \
>       php7.4-soap \
>       php7.4-opcache \
>       php7.4-sqlite3 \
>       php7.4-pgsql \
>       libapache2-mod-php7.4 \
>       composer --dry-run
NOTE: This is only a simulation!
      apt-get needs root privileges for real execution.
      Keep also in mind that locking is deactivated,
      so don't depend on the relevance to the real current situation!
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following additional packages will be installed:
  apache2-bin apache2-data apache2-utils jsonlint libapr1 libaprutil1 libaprutil1-dbd-sqlite3 libaprutil1-ldap
  libjansson4 liblua5.2-0 libonig5 libpq5 libzip5 php-composer-ca-bundle php-composer-semver
  php-composer-spdx-licenses php-composer-xdebug-handler php-json-schema php-mbstring php-psr-container php-psr-log
  php-symfony-console php-symfony-filesystem php-symfony-finder php-symfony-process php-symfony-service-contracts
  php7.4-mbstring php7.4-readline ssl-cert unzip
Suggested packages:
  apache2-doc apache2-suexec-pristine | apache2-suexec-custom www-browser fossil mercurial subversion php-pear
  php-symfony-event-dispatcher php-symfony-lock php-symfony-service-implementation openssl-blacklist zip
The following NEW packages will be installed:
  apache2 apache2-bin apache2-data apache2-utils composer jsonlint libapache2-mod-php7.4 libapr1 libaprutil1
  libaprutil1-dbd-sqlite3 libaprutil1-ldap libjansson4 liblua5.2-0 libonig5 libpq5 libzip5 php-common
  php-composer-ca-bundle php-composer-semver php-composer-spdx-licenses php-composer-xdebug-handler php-json-schema
  php-mbstring php-psr-container php-psr-log php-symfony-console php-symfony-filesystem php-symfony-finder
  php-symfony-process php-symfony-service-contracts php7.4 php7.4-cli php7.4-common php7.4-json php7.4-mbstring
  php7.4-mysql php7.4-opcache php7.4-pgsql php7.4-readline php7.4-soap php7.4-sqlite3 php7.4-xml php7.4-xsl php7.4-zip
  ssl-cert unzip
0 upgraded, 46 newly installed, 0 to remove and 0 not upgraded.
Inst libapr1 (1.6.5-1ubuntu1 Ubuntu:20.04/focal [amd64])
Inst libaprutil1 (1.6.1-4ubuntu2 Ubuntu:20.04/focal [amd64])
Inst libaprutil1-dbd-sqlite3 (1.6.1-4ubuntu2 Ubuntu:20.04/focal [amd64])
Inst libaprutil1-ldap (1.6.1-4ubuntu2 Ubuntu:20.04/focal [amd64])
Inst libjansson4 (2.12-1build1 Ubuntu:20.04/focal [amd64])
Inst liblua5.2-0 (5.2.4-1.1build3 Ubuntu:20.04/focal [amd64])
Inst apache2-bin (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst apache2-data (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [all])
Inst apache2-utils (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst apache2 (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php-common (2:75 Ubuntu:20.04/focal [all])
Inst php7.4-common (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-json (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-opcache (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-readline (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-cli (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php-composer-ca-bundle (1.2.6-1 Ubuntu:20.04/focal [all])
Inst php-composer-semver (1.5.1-1 Ubuntu:20.04/focal [all])
Inst php-composer-spdx-licenses (1.5.3-1 Ubuntu:20.04/focal [all])
Inst php-psr-log (1.1.2-1 Ubuntu:20.04/focal [all])
Inst php-composer-xdebug-handler (1.4.0-1 Ubuntu:20.04/focal [all])
Inst php-json-schema (5.2.9-1 Ubuntu:20.04/focal [all])
Inst jsonlint (1.7.2-1 Ubuntu:20.04/focal [all])
Inst libonig5 (6.9.4-1 Ubuntu:20.04/focal [amd64])
Inst php7.4-mbstring (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php-mbstring (2:7.4+75 Ubuntu:20.04/focal [all])
Inst php-psr-container (1.0.0-2 Ubuntu:20.04/focal [all])
Inst php-symfony-service-contracts (1.1.8-1 Ubuntu:20.04/focal [all])
Inst php-symfony-console (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Inst php-symfony-filesystem (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Inst php-symfony-finder (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Inst php-symfony-process (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Inst composer (1.10.1-1 Ubuntu:20.04/focal [all])
Inst libapache2-mod-php7.4 (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst libpq5 (12.6-0ubuntu0.20.04.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst libzip5 (1.5.1-0ubuntu1 Ubuntu:20.04/focal [amd64])
Inst php7.4 (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [all])
Inst php7.4-mysql (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-pgsql (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-soap (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-sqlite3 (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-xml (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst php7.4-xsl (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [all])
Inst php7.4-zip (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Inst ssl-cert (1.0.39 Ubuntu:20.04/focal [all])
Inst unzip (6.0-25ubuntu1 Ubuntu:20.04/focal [amd64])
Conf libapr1 (1.6.5-1ubuntu1 Ubuntu:20.04/focal [amd64])
Conf libaprutil1 (1.6.1-4ubuntu2 Ubuntu:20.04/focal [amd64])
Conf libaprutil1-dbd-sqlite3 (1.6.1-4ubuntu2 Ubuntu:20.04/focal [amd64])
Conf libaprutil1-ldap (1.6.1-4ubuntu2 Ubuntu:20.04/focal [amd64])
Conf libjansson4 (2.12-1build1 Ubuntu:20.04/focal [amd64])
Conf liblua5.2-0 (5.2.4-1.1build3 Ubuntu:20.04/focal [amd64])
Conf apache2-bin (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf apache2-data (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [all])
Conf apache2-utils (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf apache2 (2.4.41-4ubuntu3.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php-common (2:75 Ubuntu:20.04/focal [all])
Conf php7.4-common (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-json (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-opcache (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-readline (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-cli (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php-composer-ca-bundle (1.2.6-1 Ubuntu:20.04/focal [all])
Conf php-composer-semver (1.5.1-1 Ubuntu:20.04/focal [all])
Conf php-composer-spdx-licenses (1.5.3-1 Ubuntu:20.04/focal [all])
Conf php-psr-log (1.1.2-1 Ubuntu:20.04/focal [all])
Conf php-composer-xdebug-handler (1.4.0-1 Ubuntu:20.04/focal [all])
Conf php-json-schema (5.2.9-1 Ubuntu:20.04/focal [all])
Conf jsonlint (1.7.2-1 Ubuntu:20.04/focal [all])
Conf libonig5 (6.9.4-1 Ubuntu:20.04/focal [amd64])
Conf php7.4-mbstring (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php-mbstring (2:7.4+75 Ubuntu:20.04/focal [all])
Conf php-psr-container (1.0.0-2 Ubuntu:20.04/focal [all])
Conf php-symfony-service-contracts (1.1.8-1 Ubuntu:20.04/focal [all])
Conf php-symfony-console (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Conf php-symfony-filesystem (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Conf php-symfony-finder (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Conf php-symfony-process (4.3.8+dfsg-1ubuntu1 Ubuntu:20.04/focal [all])
Conf composer (1.10.1-1 Ubuntu:20.04/focal [all])
Conf libapache2-mod-php7.4 (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf libpq5 (12.6-0ubuntu0.20.04.1 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf libzip5 (1.5.1-0ubuntu1 Ubuntu:20.04/focal [amd64])
Conf php7.4 (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [all])
Conf php7.4-mysql (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-pgsql (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-soap (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-sqlite3 (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-xml (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf php7.4-xsl (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [all])
Conf php7.4-zip (7.4.3-4ubuntu2.4 Ubuntu:20.04/focal-updates, Ubuntu:20.04/focal-security [amd64])
Conf ssl-cert (1.0.39 Ubuntu:20.04/focal [all])
Conf unzip (6.0-25ubuntu1 Ubuntu:20.04/focal [amd64])