# proiect.POO

# Pensiune pentru Animale (C#)

Aplicație dezvoltată în C# pentru gestionarea rezervărilor, a clienților, a animalelor de companie și a capacității zilnice pe specii într-o pensiune pentru animale.

## Echipa și Împărțirea Muncii

| Membru | Rol / Modul | Clase și Enum-uri alocate | Responsabilități principale |
| :--- | :--- | :--- | :--- |
| **Stanciulescu Irina** | Utilizatori & Animale | `Specie` (enum), `Utilizator` (abstract), `Administrator`, `Proprietar`, `Animal` | Autentificare/verificare parolă, gestionarea listei de animale pe proprietar, editare nume animal și validarea expirării vaccinului (`EsteVaccinatPanaLa`). |
| **Spataru Ioana** | Pachete, Servicii & Rezervări | `StatusRezervare` (enum), `PachetCazare` (abstract), `PachetDeBaza`, `PachetCuPlimbari`, `PachetPremium`, `Serviciu`, `Rezervare` | Logica de tarifare pe noapte și disponibilitate pe specie, calculul totalului pentru servicii extra și sejur, verificarea suprapunerii datelor și tranzițiile de status (`Confirma`, `InregistreazaReceptia`, `IncheieSejur`, `Anuleaza`). |
| **Chelaru Cristina** | Gestiune centrală & Capacitate | `CapacitateSpecie`, `AgendaPensiunii` | Configurarea locurilor zilnice pe specie, crearea și administrarea rezervărilor (delegare către `Rezervare`), istoricul proprietarului și rapoartele de nopți ocupate / venituri finalizate. |

## Diagrama de Clase
![Diagrama de clase v1](Diagrama_v1.png)

