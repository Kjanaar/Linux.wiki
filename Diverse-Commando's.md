mkdir   "map aanmaken"

touch   "bestand aanmaken"

vi	"bestande bewerken"

cat >	"bestand maken met de cat commando"

mv [oude bestandsnaam] [nieuwe bestandsnaam]	"bestandsnaam hernoemen"

mv [directory van de map] [nieuwe directory vand de map]	"map verplaatsen"

echo "[Tekst]" >> [bestandsnaam]	"tekst toevoegen aan het bestand met de commando echo"

rm -r [bestandsnaam]	"bestand verwijderen"

cp (-r [voor een map]) [hele directory van bestand] [hele directory van de andere locatie]	"bestand kopieëren naar een andere map"



vi [bestandsnaam] 	"naar de vim van het bestand"

	i	"naar de invoegmode"

	v	"naar de visual mode"

	{esc}	"naar de normal mode"

		:wq(!"als root")	"opslaan en sluiten van de vi"

		:w	"opslaan van de vi"

		:q	"sluiten van de vi"


useradd		"gebruiker aanmaken"

useradd -m      "gebruiker aanmaken met home map"

groupadd	"groep aanmaken"

groupadd -g	"groep aanmaken met ID"			      voorbeeld: groupadd -g 500 groepnaam


chown        "map/bestand eigenaar wijzigen"                  voorbeeld: chown gebruikersnaam mapnaam

chgrp        "groep eigenaar wijzigen                         voorbeeld: chgrp groepnaam gebruikersnaam

usermod -aG  "gebruiker toevoegen aan een groep"              voorbeeld: usermod -aG groepnaam gebruikersnaam

gpasswd -d   "gebruiker verwijderen uit de groep"             voorbeeld: gpasswd gebruikersnaam groepnaam

chmod 	     "bestanden/map rechten wijzigen"	              voorbeeld: chmod 070 mapnaam                    #070 is een voorbeeld


zypper install 'naam van de app'

 
systemctl start 'naam van een service'           "Services aanzetten

systemctl stop  'naam van een service' .

systemctl restart 'naam van een service'

systemctl enable 'naam van een service'       "Je kan een service permanent aanzetten"


firewall-cmd --add-service=samba --permanent  "Samba service permanent toevoegen aan firewall zodat de services niet meer geblokkeerd worden"

firewall-cmd --reload

uitzondering samba server: 

setfacl -m g:groupB:r-x /home/samba/Test      "Toegang verlenen aan bepaalde groep tot bepaalde map"

setfacl -m o::--- /home/samba/Test            "Geen toegang voor other"

sudo mount -t nfs4 'IP':(directory van de map) (directory van nieuw locatie)
