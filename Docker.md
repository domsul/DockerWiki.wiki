# Kontenery
Są to pewnego rodzaju komponenty systemu informatycznego, który pełni pojedynczą, ściśle określoną funkcję w jego architekturze. Kontenery dzięki swojej lekkości i specjalizacji świetnie sprawdzają się w tworzeniu systemów opartych o architekturę mikrousługi, ponieważ nie redukują złożoności systemów, a jedynie przenoszą ją w inne miejsce. Dodatkowo kontenery pozwalają uzyskać większą elastyczność, wydajność i łatwość skalowania.
Ich działanie nie jest zależne ani od sprzętu, ani od oprogramowania, na którym są uruchamiane. Komponenty komunikujące się ze sobą mają skonfigurowane środowisko, dzięki czemu uruchomienie polega na wpisaniu odpowiedniego i pojedynczego polecenia. Jedynym warunkiem korzystania jest 64-bitowy system operacyjny Linux z wersją jądra 3.8 i wyżej, ponieważ dopiero od tej wersji kontenery pojawiły się standardowo w systemach z rodziny Linux. 
Kontenery pozwalają uruchomić wiele systemów gości w obrębie jednego systemu gospodarza, zarządzać ich zasobami i odizolować od systemu operacyjnego.

# Czym jest Docker

Docker umożliwia uruchamianie procesów w tychże kontenerach, które dostarczają procesowi wszystkie zależności, czyniąc z niego autonomiczną jednostkę, która wykonuje ściśle określone funkcje. Wprowadzony został nowy format kontenerów (runC), który implementuje standard Open Container Format (więcej informacji: [[1](https://blog.docker.com/2015/06/runc/)] [[2](https://runc.io/)]).

Dzięki Dockerowi oprócz podziału zasobów na kontenery i możliwości zarządzania nimi, dostarcza narzędzia, dzięki którym można zautomatyzować procesy wdrażania skonteneryzowanego oprogramowania. Dockery poza kontenerami wykorzystują inne istniejące rozwiązania stosowane w systemach operacyjnych Linux, takie jak:
- grupy kontrolne i przestrzenie nazw - pozwalają zarządzać dostępem do zasobów systemowych, takich jak procesor, pamięć, sieć przez poszczególne procesy.
- ujednolicony system plików - umożliwia zarządzanie plikami i katalogami z różnych systemów plików tak jakby stanowiły jeden system. Jest on zbudowany warstwowo.

Zasada działania Dockera jest podobna, jak witrualnej maszyny, z tym że Docker jest łatwiejszy w przenoszeniu, bardziej przyjazny od zasobów i zależny od systemu operacyjnego serwera.

# Architektura Dockera
Podstawowymi komponentami Dockera są:
- demon Dockera - służy do zarządzania obrazami i kontenerami,
- klient Dockera - umożliwia wydawanie poleceń demonowi. Komunikacja między inny odbywa się przez protokół HTTP. Oprócz tego, w zależności od przypadku komunikacji, wykorzystywane są gniazda. Dla komunikacji lokalnej wykorzystuje się gniazda UNIX, a dla zdalnej - TCP.
- repozytorium obrazów - przechowuje obrazy Dockera. W ekosystemie Dockera znajduje się tylko jedno oficjalne repozytorium (Docker hub - [link](https://hub.docker.com/)), które zawiera oficjalne obrazy oraz obrazy użytkowników.

Architektura Dockera obrazowo została przedstawiona na poniższym rysunku. 

![Architektura Dockera](https://sii.pl/blog/wp-content/uploads/2015/12/3.png)

*Źródło: http://blogersii.pl*

# Jak zacząć?
Aby rozpocząć pracę z Dockerem, należy go uprzednio zainstalować. Narzędzie to jest dostępne dla użytkowników GNU/Linux, użytkownicy systemów Windows oraz Mac mogą z niego skorzystać jedynie przy pomocy wirtualnej maszyny (VirtualBox) oraz programu *Docker Toolbox*, który ułatwia proces instalacji i konfiguracji Dockera, VirtualBoxa oraz pozostałych narzędzi niezbędnych do poprawnego działania. Docker jest dostępny w dwóch wersjach: **Enterprise Edition** oraz **Community Edition**. Dla początkujących, a także dla małych teamów polecana jest wersja Community, Enterprise zaś jest stworzona dla dużych zespołów i przede wszystkim przedsiębiorstw informatycznych.

# Proces instalacji - wersja Community Edition
Przed zainstalowaniem samego Dockera, należy najpierw zainstalować pakiety, które umożliwią korzystanie z repozytoriów przez HTTPS. W tym celu należy wpisać następującą komendę:

```shell
$ sudo apt-get install \
 apt-transport-https \
 ca-certificates \
 curl \
 software-properties-common
```

Następnie należy dodać oficjalny klucz Dockera i zweryfikować jego poprawność:

```shell
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - # pobieranie klucza
$ sudo apt-key fingerprint 0EBFCD88 # weryfikacja
```

Jeśli po wpisaniu powyższej komendy wyświetli się klucz fingerprint: `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88` oznacza to, że wszystko przebiegło w porządku. 

Kolejnym krokiem jest konfiguracja stabilnego repozytorium. W tym celu należy wpisać następującą komendę w zależności od rodzaju procesora:

**amd64:**

```shell
$ sudo add-apt-repository \
  "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) \
  stable"
```

**armhf:**

```shell
$ sudo add-apt-repository \
  "deb [arch=armhf] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) \
  stable"
```

Dalszy etap, to już instalacja samego Dockera, jednak należy wcześniej zrobić update zmian:

```shell
$ sudo apt-get update
```

po czym zainstalować Dockera:

```shell
$ sudo apt-get install docker-ce=<VERSION>
```
gdzie < VERSION > to wersja Dockera, którą chcemy zainstalować. Aby sprawdzić dostępne wersje, należy wykorzystać polecenie:
```shell
$ apt-cache madison docker-ce
```
W efekcie zwróci nam mniej więcej taką zawartość:
```shell
docker-ce | 17.03.0~ce-0~ubuntu-xenial | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
```
Jeśli chcemy zainstalować wersję *17.03.0*, to ostatecznie nasze polecenie będzie wyglądać następująco:

```shell
$ sudo apt-get install docker-ce=17.03.0~ce-0~ubuntu-xenial
```

Po całej operacji robimy
```shell
$ sudo apt-get update
```
i cieszymy się Dockerem!

# Pierwsze uruchomienie
Uruchomienie odpowiedniego obrazu wymaga podania komendy:
```shell
$ sudo docker run <NAME>
```
gdzie < NAME > to nazwa obrazu, który chcemy uruchomić. Na początku uruchomimy obraz *hello-world*:

```shell
$ sudo docker run hello-world
```
![docker](https://github.com/domsul/DockerWiki/blob/master/docker.png)

Jak widać, pierwsze uruchomienie mamy za sobą!

# Praktyczne przykłady
Docker to jest narzędzie, które można wykorzystać na wiele sposobów. Podobnie jak w wirtualnej maszynie, możemy na nim uruchomić **system operacyjny**.

## 1. Wirtualny system
**Przykład:**
*Uruchomimy najnowszą wersję systemu operacyjnego Ubuntu i wywołamy w nim komendę sleep 20.*

Na początku polecenie:
```shell
$ sudo docker run ubuntu:latest sleep 20
```
`ubuntu:latest` to nazwa naszego systemu, a `latest` oznacza jego najnowszą wersję. Następnie podajemy naszemu systemowi polecenie, które ma wykonać. Po uruchomeniu polecenia, obraz z systemem zostanie pobrany i uruchomiony, wykona komendę i zostanie zamknięty. Oczywiście jest to prosty przykład i w miejscu naszej komendy możemy wpisać inną, dowolnie długą i bardziej skomplikowaną.

**Inny przykład:**
*Uruchomimy system operacyjny Ubuntu i przedostaniemy się do basha.*

Polecenie:
```shell
$ sudo docker run -it ubuntu bash
```

Dzięki temu możemy wydawać wielokrotnie różne polecenia, np. `ls` bądź zainstalować jakąś aplikację, np. `vim`. Stało się to poprzez umożliwienie interaktywnego dostępu do basha poprzez ustawienie argumentu `-it`. Można powiedzieć, że teraz udało nam się uruchomić nasz własny wirtualny system!

Mechanizm Dockera pozwala także na skonfigurowanie własnego **środowiska programistycznego**.

## 2. Środowisko programistyczne

**Przykład:**
*Budowa bazy danych.*

Najpierw wyszukujemy odpowiedni dla nas obraz:
```shell
$ sudo docker search postgres
```

```
NAME                      DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
postgres                  The PostgreSQL object-relational database ...   3590      [OK]       
kiasaki/alpine-postgres   PostgreSQL docker image based on Alpine Linux   30                   [OK]
abevoelker/postgres       Postgres 9.3 + WAL-E + PL/V8 and PL/Python...   10                   [OK]
macadmins/postgres        Postgres that accepts remote connections b...   8                    [OK]
jamesbrink/postgres       Highly configurable PostgreSQL container.       5                    [OK]
eeacms/postgres           Docker image for PostgreSQL (RelStorage re...   4                    [OK]
blacklabelops/postgres    Postgres Image for Atlassian Applications       3                    [OK]
publysher/postgres-s3     A Docker-based solution for Postgres backu...   2                    [OK]
azukiapp/postgres         Docker image to run PostgreSQL by Azuki - ...   2                    [OK]
clkao/postgres-plv8       Docker image for running PLV8 1.4 on Postg...   2                    [OK]
kampka/postgres           A postgresql image build on top of an arch...   2                    [OK]
steenzout/postgres        Steenzout's docker image packaging for Pos...   1                    [OK]
eccube/postgres           Docker image for PostgreSQL extended local...   1                    [OK]
2020ip/postgres           Docker image for PostgreSQL with PLV8           1                    [OK]
debezium/postgres         PostgreSQL for use with Debezium change da...   1                    [OK]
kobotoolbox/postgres      Postgres image for KoBo Toolbox.                0                    [OK]
opencog/postgres          This is a configured postgres database for...   0                    [OK]
vrtsystems/postgres       PostgreSQL image with added init hooks, bu...   0                    [OK]
1maa/postgres             PostgreSQL base image                           0                    [OK]
studionone/postgres       Postgres Docker image with postgres uuid-o...   0                    [OK]
coreroller/postgres       official postgres:9.4 image but it adds 2 ...   0                    [OK]
beorc/postgres            Ubuntu-based PostgreSQL server                  0                    [OK]
timbira/postgres          Postgres  containers                            0                    [OK]
examus/postgres           Postgres with change password                   0                    [OK]
camptocamp/postgres       Docker image for PostgreSQL including some...   0                    [OK]
```

Wyświetli nam się lista wszystkich dostępnych obrazów Postrgresa. Nas interesuje "czysty" Postgres, oznaczony [OK] w kolumnie official. Wpisując
```shell
$ sudo docker run -d -p 5433:5433 --name="pstgrs" postgres
```
pobierzemy i uruchomimy najnowszą wersję Postgresa w tle (`-d`) na porcie 5433 (`-p numer portu`), a naszej uruchomionej aplikacji nadamy nazwę `pstgrs`, dzięki czemu będziemy mogli się do niej w łatwy sposób odwołać (zamiast podając ID kontenera). Teraz wypiszemy obecnie umieszczone bazy danych i stworzymy nową.

```shell
$ sudo docker exec pstgrs psql -U postgres -c"\list"
```
```shell
                                 List of databases
   Name    |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges   
-----------+----------+----------+------------+------------+-----------------------
 postgres  | postgres | UTF8     | en_US.utf8 | en_US.utf8 | 
 template0 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
           |          |          |            |            | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
           |          |          |            |            | postgres=CTc/postgres
(3 rows)
```
Polecenie `exec` umożliwia nam wywołanie polecenia naszemu kontenerowi. Za jego pomocą możemy wywołać polecenie do naszego Postgresa wypisujące wszystkie utworzone bazy danych (`"\list"`).

Czas na utworzenie nowej bazy "*przykladowa*".

```shell
$ sudo docker exec pstgrs psql -U postgres -c"CREATE DATABASE przykladowa"
$ sudo docker exec pstgrs psql -U postgres -c"\list"
```

```shell
    Name     |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges   
-------------+----------+----------+------------+------------+-----------------------
 postgres    | postgres | UTF8     | en_US.utf8 | en_US.utf8 | 
 przykladowa | postgres | UTF8     | en_US.utf8 | en_US.utf8 | 
 template0   | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
             |          |          |            |            | postgres=CTc/postgres
 template1   | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
             |          |          |            |            | postgres=CTc/postgres
(4 rows)

```

Udało się!

# Zapisywanie zmian w Dockerze
Systemy plików Dockera są tymczasowe. Jeśli zamkniemy bez zapisania i na nowo otworzymy naszego Dockera, wszystkie dane, które do tej pory wykonaliśmy przepadną. Jeśli chcemy na naszym wirtualnym systemie coś zainstalować/odinstalować/utworzyć albo usunąć pliki lub katalogi, a następnie to zapisać lokalnie, musimy:

1. Wyjść z kontenera poleceniem `exit`.
2. Wpisać komendę
```
$ docker commit -m "Opis zmian" -a "Autor" IDkontenera lokalizacja
```
3. Wypisać listę dostępnych kontenerów.

Zobaczymy listę pobranych kontenerów oraz nasz dodany obraz!

# Docker-Compose
Jak widać, możemy uruchamiać obrazy Dockera z wieloma różnymi argumentami. O ile takie polecenie jednorazowo wpisywane nie sprawia nam wiele uciążliwości, tak wpisywanie go przy każdym uruchomieniu może być nieco niewygodne. Z pomocą w takich sytuacjach przychodzi **Docker-Compose**. Jest to narzędzie, które umożliwia nam zdefiniowanie jednego lub nawet kilku kontenerów. Konfigurację środowiska przechowujemy w pliku *docker-compose.yml*.

**Przykład:**
*Zapisujemy konfigurację naszego Postgresa z powyższych przykładów, z tym że dodamy definicję zmiennych środowiskowych, które umożliwią utworzenie konta użytkownika*

```shell
pstgrs:
  image: postgres
  environment:
    - POSTGRES_PASSWORD=haslo
    - POSTGRES_USER=login
  ports:
    - "5433:5433"
```

`pstgrs` to nasz identyfikator, `image` wskazuje na nazwę obrazu, `environment` to zdefiniowanie zmiennych środowiskowych, a `ports` ustawia numery portów. To wszystko należy uruchomić poleceniem:

```shell
$ docker-compose up
```

O wiele szybsze i wygodniejsze staje się uruchomienie naszych obrazów z wieloma różnymi parametrami.

# Podsumowanie
Powyższe przykłady były jedynie zalążkiem tego, co tak naprawdę możemy sporządzić za pomocą Dockera. Projekt ten dynamicznie się rozwija i możliwe, że w krótkim czasie będziemy mogli mówić o rozszerzonych funkcjonalnościach.