# Skills
* Log pārlasīšana (katru dienu). Grafikos jāmeklē anomālijas un novirzes no normas, piemēram ilgstoša sistēmas noslodze batch procesu laikā, pārāk liels atmiņas izlietojums, straujs diska vietas samazinājums utml.
* Regulāro procesu log pārlasīšana (e-pastos, db backup, closeday, ikdienas e-pastu izsūtīšana. E-pastu izsūtīšanā jāskatās ne tikai vai nav kļūdu, bet arī vai pietiek procesu - ja pēdējie ciklā sūta, tātad jāpalielina iterāciju skaits)
* Sistēmas log failu pārskatīšana. Pēc būtības /var/log/syslog un citi, bet lai atvieglotu procesu, es izmantoju logwatch (sūta daily digest uz e-pastu)
* Backup arhīvu dublēšana. Pagaidu risinājums, rsync -avzh <username>@<domain>:/var/backup /<something>/<something>/<something>/<something>/<something>/
* Versijas uzstādīšana, vienmēr jāveic ar bash /srv/mintos/app/prod.sh, obligāti jānorāda parametri, parametrus skatīt skriptā.
Reizi nedēļā mysqltuner.pl un neregulāri pt-query-digest analīze mysql slow audita žurnālam
* Sistēmu atjauninājumi. Jālasa OS pakotņu changelog, jāuzstāda secīgi dev - alpha - beta - prod. Var neuzstādīt kamēr esmu prom, BET jālasa changelog un jāizvērtē ietekme. Pirms virzīt uz nākamo vidi, jāpārbauda ietekmētā funkcionalitāte. Uzstādīšana ar sistēmas downtime, ja ir ietekmētas aplikācijas izmantotās komponentes. Sistēmas nekad nepārstartē!
* Mēneša pirmajā datumā jāieraksta db backup nodošanai fort (bet tad jau es būšu atpakaļ). Pēdējo DB backup ieliek zip failā ar paroli, zip failu ieraksta CD. CD nodod Mārtiņam Valteram, paroli viņam nosūta caur slack.