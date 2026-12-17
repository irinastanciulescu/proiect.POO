# proiect.POO

# Pensiune pentru Animale (C#)

Aplicație dezvoltată în C# pentru gestionarea rezervărilor, a clienților, a animalelor de companie și a capacității zilnice pe specii într-o pensiune pentru animale.

## Echipa și Împărțirea Muncii

| Membru | Rol / Modul | Funcționalități și reguli | Clase și Enum-uri alocate | Responsabilități principale (domeniu și interacțiune) | Componentă tehnică (Nivel A) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Stanciulescu Irina** | Utilizatori & Animale | **F1** (autentificare și rol), **F2** (animale proprii), **F3** (vaccinări), **R3** (valabilitate vaccin) | `Specie` (enum), `Utilizator` (abstract), `Administrator`, `Proprietar`, `Animal` | Autentificare și verificare parolă (`VerificaParola`), gestionarea listei de animale pe proprietar (`AdaugaAnimal`, `DetineAnimal`), editarea numelui (`ModificaNume`), înregistrarea și validarea vaccinului (`ActualizeazaVaccin`, `EsteVaccinatPanaLa`), plus meniurile de login, animale și vaccinări. | Persistență JSON (**A5**, **A6**): `IStorage` + `JsonStorage` (salvare/încărcare, fișier lipsă cu date inițiale, fișier corupt fără crash). |
| **Spataru Ioana** | Pachete, Servicii & Rezervări | **F6** (servicii și încheiere sejur), logica internă **F4**, **F5**, **F7**, **R1**, **R4**, polimorfism (**A3**), ciclu de viață (**A4**) | `StatusRezervare` (enum), `PachetCazare` (abstract), `PachetDeBaza`, `PachetCuPlimbari`, `PachetPremium`, `Serviciu`, `Rezervare` | Tarifare polimorfică pe noapte și disponibilitate pe specie (`CalculeazaTarifNoapte`, `EsteDisponibilPentru`), calculul totalului pentru servicii extra și sejur (`CalculeazaTotal`), verificări de interval (`NrNopti`, `SeSuprapuneCu` între două intervale, `ContineNoapte`), adăugarea serviciilor (`AdaugaServiciu`), tranzițiile de status cu excepții (`Confirma`, `InregistreazaReceptia`, `IncheieSejur`, `Anuleaza`), plus meniurile pentru pachete, servicii și încheierea sejurului. | Fluxul principal (`Program.cs`, legarea meniurilor după rol, conturile/datele inițiale de test) și coordonarea slide-urilor finale (**A8**). |
| **Chelaru Cristina** | Gestiune centrală & Capacitate | **F3** (capacitate), **F8** (istoric propriu), **F9** (raport), coordonare **F4–F7**, verificări globale **R2** și **R3** (capacitate pe noapte) | `CapacitateSpecie`, `AgendaPensiunii` | Configurarea locurilor zilnice pe specie 1–20 (`ActualizeazaLocuri`, `SeteazaCapacitate` fără scădere sub rezervările active), crearea și administrarea rezervărilor prin agregat cu verificarea suprapunerilor și capacității (`CreeazaRezervare`, `ConfirmaRezervare`, `InregistreazaReceptia`, `AdaugaServiciu`, `IncheieSejur`, `AnuleazaRezervare`), istoricul proprietarului (`IstoricProprietar`) și rapoartele (`NoptiOcupate`, `VenituriFinalizate`), plus meniurile pentru capacitate, rezervări, istoric și rapoarte. | Izolarea consolei (**A6**): `IUserInterface` + `ConsoleUI` (afișare, citire și validare date de la tastatură). |
## Diagrama de Clase
![Diagrama de clase v1](Diagrama_v1.png)

