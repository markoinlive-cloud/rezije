# Režije

Android aplikacija na hrvatskom za praćenje računa stana. Tamni gradijenti, velike kartice i statusi u boji oblikovani su kao vlastito sučelje nadahnuto Apple TV-om.

## Izrada APK-a

1. Raspakiraj ZIP i otvori mapu Rezije u Android Studiju.
2. Koristi JDK 17 i Android SDK Platform 35. Za prvo preuzimanje ovisnosti treba pristup Google Maven i Maven Central repozitorijima.
3. Projekt koristi Android Gradle Plugin 8.7.3. Ako Android Studio zatraži Gradle distribuciju, odaberi Gradle 8.9. Uz zasebno instaliran Gradle 8.9 u korijenu projekta pri izvođenju naredbe `gradle :app:assembleDebug` nastaje `app/build/outputs/apk/debug/app-debug.apk`.
4. U Android Studiju možeš i pokrenuti projekt izravno na povezanom Android uređaju. Podržan je Android 8.0 i noviji.

## Upotreba

- **Skeniraj račun** otvara kameru ili odabir postojeće fotografije. ML Kit čita tekst lokalno. Aplikacija predlaže naziv, kategoriju, iznos i rok iz uobičajenih hrvatskih oznaka na računu. Provjeri prijedlog prije spremanja. Izvorni tekst možeš otvoriti u tom istom pregledu.
- **Ručni unos** radi i bez slike. Nakon spremanja račun možeš otvoriti, urediti ili izbrisati.
- **Označi plaćeno** bilježi datum uplate, boji karticu zeleno i odmah skida iznos s ukupnog duga. Poništavanje uplate vraća račun u crveno.
- **Uključi podsjetnike** odobrava Android obavijesti. Aplikacija provjerava dospjele račune oko 9 ujutro po vremenu uređaja. Zadnjeg dana mjeseca šalje ukupni iznos neplaćenih računa. Android može odgoditi obavijest zbog postavki baterije. Nakon ponovnog pokretanja uređaja aplikacija obnavlja raspored.
- Računi su pohranjeni lokalno na uređaju. Fotografija snimljena kroz aplikaciju koristi se za prepoznavanje teksta i briše se nakon obrade. Brisanje podataka aplikacije ili deinstalacija brišu evidenciju.

## Provjera na uređaju

Skeniraj čitljiv račun s iznosom i rokom. Provjeri prepoznate podatke i kategoriju. Spremi račun, označi plaćanje i poništi ga te svaki put provjeri ukupni dug. Ponovno pokreni aplikaciju i provjeri da je stanje sačuvano. Odobri obavijesti i spremi račun s današnjim datumom kako bi provjerio obavijest o roku.


## Izradi APK preko GitHuba

1. Napravi privatni repozitorij na GitHubu.
2. Raspakiraj ZIP i prenesi sadržaj mape `Rezije` u korijen repozitorija. Na istoj razini trebaju biti `app/`, `.github/`, `build.gradle` i `settings.gradle`. Ako su skrivene mape nevidljive pri prijenosu, zasebno dodaj `.github/workflows/android.yml` putem opcije **Add file → Create new file**.
3. Otvori **Actions → Izradi Android APK**. Prvi commit pokreće izradu. Ručno je pokreni s **Run workflow**.
4. Kad je izrada zelena, pod **Artifacts** preuzmi **Rezije-Android-APK**, raspakiraj ZIP i otvori `app-debug.apk` na mobitelu.
5. GitHub izrada daje testni APK. Za redovite nadogradnje koje čuvaju podatke, potpisuj izdanja istim trajnim ključem. Nemoj deinstalirati postojeću aplikaciju radi instaliranja nove testne verzije ako u njoj imaš račune koje želiš zadržati.

## Geste

- Povuci neplaćenu karticu udesno da je označiš plaćenom. Ako promijeniš mišljenje, na zelenoj kartici pritisni **Poništi uplatu**.
- Povuci ulijevo da odgodiš podsjetnik za mjesec dana. Za račun koji još nije dospio, mjesec se računa od roka. Za već odgođeni račun mjesec se računa od aktivnog datuma odgode. Izvorni rok i dug i dalje su vidljivi. Aktivna odgoda isključuje račun i iz mjesečne obavijesti. Možeš je poništiti iz **Detalja**.
- Kratki pomak kartice vraća je na mjesto. Okomiti pokret pomiče popis. Gumbi za plaćanje i odgodu dostupni su i bez geste.