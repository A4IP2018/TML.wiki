<- <a href=https://github.com/A4IP2018/HomeworkManager/wiki/Cuprins>Inapoi la Cuprins</a>

##### Descriere

- Laravel este un framework PHP gratis si open-source bazat pe arhitecura **MVC**(Model-View-Controller)
- Pentru acest proiect, se va folosii versiunea 5.4 ( https://laravel.com/docs/5.4 )

##### Configurare

- Atunci cand cineva introduce o noua dependenta via composer, trebuie ca toata lumea, din folderul proiectului, sa ruleze comanda `composer install`, ceea ce v-a instala local toate dependentele adaugate. Exista si comanda `composer update` pe care o putem folosii, dar nu este indicata deoarece pe langa instalarea dependentelor, le si updateaza la versiuni mai noi, astfel lasand loc pentru buguri. Aceasta comanda, `composer install` **TREBUIE** rulata si la aducerea initiala a proiectului.
- **.env** este fisierul de configurare al aplicatiei, tot ceea ce inseamna parole secrete sau configurari se vor pune aici.
- Atunci cand se aduce prima data proiectul, sau cineva face o modificare in **.env.example**, acest fisier **TREBUIE** copiat si pus in directorul proiectului sub numele de **.env**. Acest fisier **.env** NU se va comite, el este doar pentru configurarea locala.
- Atunci cand cineva modifica **.env** si adauga o noua variabila, **TREBUIE** sa o adauge si in **.env.example**, **FARA** a specifica valoarea acelei variabile, deoarece **.env.example** este fisierul care se va comite pe server, **.env** este fisierul care ramane local.
- Vom crea in phpMyAdmin o baza de date numita ip_project (conventie; nu schimbati numele !). Codificarea aleasa va fi utf8_unicode_ci. Gasiti codificarea fix in dreapta numelui tabelului (default e latin_swedish_ci, schimbati in ce am spus mai sus). Dupa ce ne-am facut baza de date
- Mergem in fisierul .env si modificam urmatoarele randuri:

DB_DATABASE=ip_project

DB_USERNAME=root

DB_PASSWORD=


##### Informatii folositoare
- Documentatia framework'ului poate fi gasita aici: https://laravel.com/docs/5.4/
- Unul dintre cele mai bune tutoriale video/audio de pe internet despre laravel se afla aici: https://laracasts.com/series/laravel-from-scratch-2017 Este explicat tot foarte la obiect, iar video'urile sunt destul de scurte.
- Fiind o structura MVC vom avea desigur un folder pentru Modele (fisiere cu legatura la baza de date, se vor pune in directorul /app), un folder pentru View ( paginile pe care utilizatorul le vede, se vor pune in /resources/views) si un folder pentru fisierele Controller (logica aplicatiei, punctul intermediar intre modele si fisierele view, se vor plasa in folderul /app/http/Controllers)
- La preluarea proiectului veti vedea ca sunt deja create fisiere pentru fiecare componenta, TREBUIE sa le urmam conventiile ( ex: comentarii inaintea functiilor cu ce face acea functie, ce returneaza functia, ce parametrii primeste ) 

