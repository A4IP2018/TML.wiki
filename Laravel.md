<- <a href=https://github.com/A4IP2018/HomeworkManager/wiki/Cuprins>Inapoi la Cuprins</a>

##### Descriere

- Laravel este un framework PHP gratis si open-source bazat pe arhitecura **MVC**(Model-View-Controller)
- Pentru acest proiect, se va folosii versiunea 5.4 ( https://laravel.com/docs/5.4 )

##### Configurare

- Atunci cand cineva introduce o noua dependenta via composer, trebuie ca toata lumea, din folderul proiectului, sa ruleze comanda `composer install`, ceea ce v-a instala local toate dependentele adaugate. Exista si comanda `composer update` pe care o putem folosii, dar nu este indicata deoarece pe langa instalarea dependentelor, le si updateaza la versiuni mai noi, astfel lasand loc pentru buguri. Aceasta comanda, `composer install` **TREBUIE** rulata si la aducerea initiala a proiectului.
- **.env** este fisierul de configurare al aplicatiei, tot ceea ce inseamna parole secrete sau configurari se vor pune aici.
- Atunci cand se aduce prima data proiectul, sau cineva face o modificare in **.env.example**, acest fisier **TREBUIE** copiat si pus in directorul proiectului sub numele de **.env**. Acest fisier **.env** NU se va comite, el este doar pentru configurarea locala.
- Atunci cand cineva modifica **.env** si adauga o noua variabila, **TREBUIE** sa o adauge si in **.env.example**, **FARA** a specifica valoarea acelei variabile, deoarece **.env.example** este fisierul care se va comite pe server, **.env** este fisierul care ramane local.