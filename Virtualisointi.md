# Virtualisointiympäristöt

Työasemiin asennettiin virtualisointia varten Microsoft Hyper-V ja VMWare Workstation Pro.

## Hyper-V

Hyper-V otettiin käyttöön lisäämällä siihen liittyvät Windows ominaisuudet (feature) ohjauspaneelin avulla: `Control Panel - Programs and Features`

<img width="465" height="299" alt="image" src="https://github.com/user-attachments/assets/d1cc6999-fc71-4dc3-b056-8c67a5210860" />

Valitsemalla Hyper-V valintaruudun asennetaan kaikki komponentit:

<img width="415" height="368" alt="image" src="https://github.com/user-attachments/assets/041cc1d5-7356-42e1-9fa8-423ed09c70e3" />

### Hyper-V-hallintaoikeudet
Jotta tietokoneen käyttäjät pääsevät luomaan uusia Hyper-V-järjestelmiä, heille on annettava oikeudet käyttää Hyper-V Manager -sovellusta. Se tehdään lisäämällä käyttäjä paikalliseen `Hyper-V Administrators`-käyttäjäryhmään. Jos halutaan, että kaikki toimialueen käyttäjät saavat luoda ja konfiguroida virtuaalikoneita, lisätään toimialueen `Domain Users`-ryhmä paikallisen `Hyper-V Administrators`-ryhmän jäseneksi. Asetus tehdään seuraavasti:

Avaa `Control Panel` ja sieltä `User Accounts`. 

<img width="786" height="340" alt="image" src="https://github.com/user-attachments/assets/c223af0f-a23f-4899-8daf-ea24e1ea9deb" />

Paina `Manage User Accounts`, siirry `Advanced`-välilehdelle ja paina `Advanced`-painiketta. Avautuvasta ikkunasta valitaan `Hyper-V Managers`-ryhmä:

<img width="923" height="545" alt="image" src="https://github.com/user-attachments/assets/24c5f7f2-558d-4e78-ab0c-f38acc978bc1" />

Ryhmän avaamisen jälkeen painetaan `Add...`-painiketta ja lisätään toimialueesta (Location starasoft.intra) `Domain Users`-ryhmä. Lisäksi lisätään paikallinen asennusksessa käytetty tunnus ryhmään.