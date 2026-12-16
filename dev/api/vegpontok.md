# Végpontok

Az app által ténylegesen hívott összes Neptun-végpont. Az útvonalak az `<alap URL>/api/` utáni részt adják meg (modern API), kivéve a "Régi API" szakaszt. Az alap URL a bejelentkezéskor elmentett intézmény URL, lásd [README.md](README.md).

Az `API-DOCS/endpoints.md` ennél bővebb, mert az **összes** megfigyelt route-ot (180 darab) felsorolja, de ott csak 16-ot jelöl "az NHNK használja" címkével, a 2.0.0-s állapot szerint. Itt a jelenlegi kód a mérvadó, ami ennél többet hív. A kutatási lista a többi route-ot is tartalmazza, ha új funkcióhoz keresel végpontot.

{% hint style="info" %}
Minden modern végpont `Authorization: Bearer <accessToken>` fejlécet kap. A hívó függvények a `getRequestWithStatus` útján egyszer újrapróbálnak lejárt tokennel (lásd [hitelesites.md](hitelesites.md)). A lista, `sortAndPage.*` paraméterű végpontoknál a `lastRow` indexnek tűnik, nem darabszámnak (`firstRow=0&lastRow=1` két elemet adott vissza), és előfordulhat, hogy egy sor két oldalon is szerepel, ezért az `ExamCenterApi` deduplikál.
{% endhint %}

A mintaválaszok rövidítettek, a nem használt mezőket kihagytuk, az értékek kitaláltak (`ABC123`, `minta.hallgato`). A "Dart" oszlop a hívó függvényt adja meg.

## Hitelesítés

| Metódus | Útvonal | Törzs | Használat | Dart |
| --- | --- | --- | --- | --- |
| `POST` | `Account/Authenticate` | `userName`, `password`, `captcha`, `captchaIdentifier`, `token`, `LCID` | bejelentkezés és 2FA kód beküldése | `InstitutesRequest._tryModernLogin`, `submitTwoFactorCode` |
| `GET` | `Account/Authenticate` | nincs | csak élet-ellenőrzés: a szerver JSON hibával utasítja vissza | `InstituteFailover._isAlive`, `NeptunOutageWatch.buildProbeUri` |
| `POST` | `Account/GetNewTokens` | `{}` | új access token | `_APIRequest.tryTokenRefresh` |
| `POST` | `Account/OuterLogin` | `guid`, `lcid` | ELTE: a portál `guid`-jének cseréje tokenre | `ElteOuterLogin._exchangeOuterLogin` |

A kérés- és válaszalakok részletes leírása a [hitelesites.md](hitelesites.md) fájlban van.

## Profil és általános adatok

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `POST` | `SetLanguage` | törzs: `{"lcid": 1038}` | a Neptun felületi nyelvének beállítása az app nyelvéhez igazítva. `hu` esetén 1038, `de` esetén 1031, más nyelven 1033. Főképernyő indulásakor és nyelvváltáskor fut. | `NeptunExtrasApi.setServerLanguage` |
| `GET` | `PersonalData/GetGeneralUserData` | nincs | a profil sorai | `NeptunExtrasApi.getProfile` |
| `GET` | `General/GetUserAvatar` | `imageSizeType=Normal` | profilkép Base64-ben | `NeptunExtrasApi.getProfile` |
| `GET` | `PersonalData/GetStudentPersonalDocuments` | nincs | személyes okmányok | `NeptunExtrasApi.getProfile` |
| `GET` | `BankAccount/GetDefaultBankAccountNumber` | nincs | alapértelmezett bankszámlaszám | `NeptunExtrasApi.getProfile` |
| `GET` | `dashboard/actualterm` | nincs | `financialStatus`: ha "Állami ösztöndíjas", a fizetések fül rejtve marad | `FinancingRequest.fetchFinancialStatus` |
| `GET` | `dashboard/creditprogress` | nincs | a képzés kreditszükséglete (`requiredCredit`) | `ProgressRequest.getRequiredCredits` (`ModernApi.fetchData`) |

A `getProfile` négy hívást indít párhuzamosan (`Future.wait`), és mindegyik hibája egyenként `null`-ra esik vissza. Ha mind a négy `null`, a gyorsítótárból olvas (`ExtrasCache_profile`).

```json
// GET PersonalData/GetGeneralUserData (rövidítve, a szerver egyéb mezői is jönnek)
{ "data": { "name": "Minta Hallgató", "firstName": "Hallgató", "lastName": "Minta",
            "birthName": "Minta Hallgató", "email": "minta.hallgato@example.hu" },
  "notification": [] }

// GET General/GetUserAvatar?imageSizeType=Normal
{ "data": { "image": "<Base64>" }, "notification": [] }

// GET dashboard/creditprogress
{ "data": { "completedCredit": 96, "requiredCredit": 180,
            "sumRequiredSubjectCredit": null, "hasCompletedCourseRequirements": false },
  "notification": [] }
```

A `dashboard/creditprogress` és az `advancement/creditprogress` azonos alakú, a többi összegző mező a megfigyelt fiókon `null` volt, ezért az app csak a `requiredCredit` értéket használja (és csak ha pozitív egész).

## Képzések és képzésváltás

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `MyTrainings` | nincs | a hallgató képzései | `TrainingSwitcher.fetchTrainings` |
| `GET` | `Calendar/GetStudentTrainings` | nincs | az órarendhez szükséges `studentTrainingId`. Tartalék a `MyTrainings`-hez, és ebből derül ki az aktív képzés, ha a `MyTrainings` nem jelöli. | `CalendarRequest.getStudentTrainingId`, `TrainingSwitcher.fetchTrainings` |
| `POST` | `MyTrainings/{studentTrainingId}` | üres törzs | az aktív képzés átváltása | `TrainingSwitcher.switchTo`, `restorePreferredTrainingIfNeeded` |

A Neptun **minden bejelentkezéskor új `studentTrainingId`-t generál**, ezért az app a képzést a `code|név` kulccsal (`StudentTraining.stableKey`) jegyzi meg, és bejelentkezés után ezzel állítja vissza (`restorePreferredTrainingIfNeeded`).

```json
// GET Calendar/GetStudentTrainings
{ "data": [
    { "studentTrainingId": "<guid>", "trainingName": "Programtervező informatikus BSc",
      "code": "BSc-PTI", "trainingLevel": "Alapképzés", "faculty": "IK",
      "enrolmentYear": "2023/24/1", "actualStudentTraining": true }
  ], "notification": [] }
```

A `POST MyTrainings/{id}` a `postEmpty` segítségével megy, az eredménye csak sikeres vagy sikertelen (2xx).

## Órarend

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `Calendar/GetCalendarEvents` | `startDate`, `endDate` (ISO 8601, időzóna nélkül), `studentTrainingIds[0]`, `displayClasses`, `displayExams`, `displayOnlineMeetings=false`, `displayOtherEvents=true`, `displayPeriods`, `displayTasks=true` | egy hét eseményei | `CalendarRequest.makeCalendarRequest` |
| `GET` | `Calendar/GetCourseDetails` | `classInstanceId`, `webexMeetingId=null` | egy óra terme és oktatója, ha az események nem tartalmazzák | `CalendarRequest.getCourseDetails`, `fillMissingDetails` |
| `GET` | `Tasks/GetTaskDetail` | `midtermTaskId` | egy beadandó tárgya, típusa, eredménye | `CalendarRequest.fillMissingDetails` |
| `GET` | `Calendar/GetLinksForCalendarExport` | nincs | az iCal exportlink (`data.urlForWebCalendars`) | `CalendarRequest._fetchIcsFallback` |
| `GET` | az iCal exportlink maga | nincs | egész félév `.ics` formában. A link önmagában hitelesít, ezért **hitelesítő adatként** kezeljük: nincs naplóban, nem kerül a hálózati nyomkövetőbe. | `CalendarRequest._fetchIcsFallback` |

A `displayClasses`, `displayExams` és `displayPeriods` értékét a felhasználó beállításai adják (`getDisplayClasses` stb.). A hét kezdete és vége a `weekStartFor` és `weekEndFor` számításból jön (hétfő 00:00 és vasárnap 23:59:59).

```json
// GET Calendar/GetCalendarEvents (rövidítve)
{ "data": [
    { "startDate": "2026-09-14T08:00:00", "endDate": "2026-09-14T09:30:00",
      "name": "Analízis I.", "courseCode": "MAT101-01", "rooms": "E-101",
      "courseTutor": "Dr. Minta Anna", "eventTypeId": 0,
      "classInstanceId": "<guid>", "id": "<guid>" }
  ], "notification": [] }
```

Az `eventTypeId` jelentése: 0 óra, 1 vizsga, 1-nél nagyobb feladat vagy beadandó (`CalendarEntry.isExam`, `isTask`). A leképezés tartalék mezői: `rooms` vagy `room`, `name` vagy `subjectName`, és a feladat azonosítója az `id`, `taskId` vagy `midTermTaskId` közül az első kitöltött.

**Tartalék út.** Ha a `GetCalendarEvents` üres, hibás, vagy nincs képzésazonosító, az app az iCal exportra esik vissza: a `GetLinksForCalendarExport`-ból kiolvassa a linket, letölti, és a `parseIcsEntries` értelmezi. A `SUMMARY` sor alakja: `Tárgy (kód - kurzus) - Oktató - Típus`. A link elmentve marad (`setIcsExportUrl`). Ha a letöltés nem `200`, a link törlődik, mert egy újragenerált link érvényteleníti a régit. A letöltött naptár 6 órán át gyorsítótárazott.

## Jegyek, indexkönyv, tárgyak

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `TakenSubjects/Terms` | nincs | a félévek listája (`value`, `text`) | `MarkbookRequest.getSemesterHistory`, `getMarkbookSubjects`, `SubjectDetailsRequest.withIds`, `SubjectGraphRepository.loadOrSync` |
| `GET` | `TakenSubjects` | `request.termId`, `sortAndPage.firstRow=0`, `sortAndPage.lastRow=50` (a tárgygráf 100-at kér) | egy félév felvett tárgyai | `MarkbookRequest._fetchTermSubjects`, `getMarkbookSubjects`, `SubjectDetailsRequest.withIds` |
| `GET` | `SubjectCourse/GetSubjectDetails` | `subjectId`, `termId` | eredmény, követelmény, oktató, óraszám, leírás | `MarkbookRequest._fetchSubjectGrade`, `SubjectDetailsRequest.fetch` |
| `GET` | `SubjectCourse/GetGeneralRequirements` | `subjectId`, `curriculumTemplateId`, `curriculumTemplateLineId` | tantervi tárgy előkövetelménye szabálykifejezésként | `SubjectGraphRepository.loadOrSync` |
| `GET` | `PrintableTemplates/GetPrintSubjectThematicsFormTypeId` | nincs | `formTypeId`, `subFormTypeId` | `SubjectDetailsRequest.downloadThematics` |
| `GET` | `PrintableTemplates/GetPrintableTemplatesList` | `formType`, `subFormType` | sablonok (`formsId`) | `SubjectDetailsRequest.downloadThematics` |
| `GET` | `PrintableTemplates/PrintSubjectThematics` | `formId`, `termId`, `subjectId` | a tematika PDF-ben (`application/pdf`) | `SubjectDetailsRequest.downloadThematics` (`_APIRequest.getBytes`) |
| `GET` | `OfferedGrades/GetOfferedGrades` | `sortAndPage.firstRow=0`, `sortAndPage.lastRow=50` | megajánlott jegyek | `OfferedGrades.fetch`, `checkAndNotify` (`lib/offered_grades.dart`) |

**A jegyek lekérése N+1 kérés.** A `TakenSubjects` csak a tárgyakat adja, az eredmény tárgyankénti `GetSubjectDetails`-ből jön. A `getSemesterHistory` ezért:

* a lezárt féléveket külön gyorsítótárazza (`TermCache_<termId>`, 30 napos érvényesség), és csak a legújabb félévet kéri le újra,
* a tárgyakat 6-os csoportokban kéri (`batchSize`), mert az egyszerre kilőtt kérések szabályozást váltanak ki,
* legfeljebb két félévet kér egyszerre.

Az eredmény értelmezése (`_fetchSubjectGrade`): ha van `subjectResult`, a `passed` adja a teljesítést, a számjegy a `resultValue`, ennek hiányában a `resultName` szövegéből (`jeles`, `jó`, `közepes`, `elégséges`, `elégtelen`, `megfelelt`) számolódik. Ha nincs `subjectResult`, de a `subjectStatus.statusText` "Teljesített", a tárgy teljesített, érdemjegy nélkül (`grade = 0`, így az átlagot nem rontja).

```json
// GET TakenSubjects/Terms
{ "data": [ { "value": "70635", "text": "2026/27/1" }, { "value": "70112", "text": "2025/26/2" } ],
  "notification": [] }

// GET TakenSubjects?request.termId=70635&sortAndPage.firstRow=0&sortAndPage.lastRow=50
{ "data": [ { "subjectId": "<guid>", "subjectCode": "MAT101", "subjectName": "Analízis I.\t",
              "subjectCredit": 5, "requirementType": "Vizsga" } ], "notification": [] }

// GET SubjectCourse/GetSubjectDetails?subjectId=<guid>&termId=70635
{ "data": {
    "requirementType": "Vizsga", "ownerPrintName": "Dr. Minta Anna",
    "interiorOrganization": "Matematika Tanszék", "preRequirement": "",
    "description": "<p>Tematika...</p>", "downloadSubjectThematicsEnabled": true,
    "classesPerWeek": [ { "courseType": "Előadás", "classesPerWeek": 2 } ],
    "classesPerTerm": [ { "courseType": "Előadás", "classesPerTerm": 28 } ],
    "subjectResult": { "typeName": "Ötfokozatú érdemjegy", "passed": true,
                       "resultValue": 4, "resultName": "Jó" },
    "subjectStatus": { "statusText": "Teljesített" } },
  "notification": [] }
```

**Tematika letöltése.** Három lépés: típus lekérése, sablonlista, majd a PDF. A válasz fejlécéből (`Content-Disposition: filename=...`) jön a fájlnév, ennek hiányában `tematika.pdf`. A letöltött bájtok első négy bájtja `%PDF` kell legyen, különben az app nem menti el (egy hibaoldal "PDF"-ként elmentve megnyithatatlan lenne).

**Megajánlott jegyek.** A mezőnevek nincsenek élő válaszból igazolva. A feldolgozó (`OfferedGrades.parse`) sok kulcsot próbál (`subjectName`, `result`, `indexLineEntryId` stb.), és ismeretlen alaknál a nyers szöveget mutatja. A háttér-munkamenet is hívja új jegy értesítéshez, az első futás némán feltölti a "látott" listát.

## Vizsgák

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `Exam/GetTerms` | nincs | vizsgaidőszaki félévek (`value`, `text`) | `ExamCenterApi.load` |
| `GET` | `ExamRegistration/GetExamsList` | `request.termId`, `sortAndPage.firstRow`, `sortAndPage.lastRow` | meghirdetett vizsgák tárgyanként | `ExamCenterApi.fetchOffered` |
| `GET` | `ExamRegisteredExams/GetRegisteredExamsList` | ugyanazok | a hallgató jelentkezései | `ExamCenterApi.fetchRegistered` |
| `GET` | `ExamOverview/GetAvailableExamsCount` | nincs | `examsCount`, `isThereNowExamPeriod` | `ExamCenterApi.load` |

Az `ExamCenterApi._paged` 100 soros oldalakat kér, legfeljebb 5 oldalt. Az oldalak közt a `firstRow` az eddig kapott sorok számával nő. A meghirdetett vizsgák, a jelentkezések és a darabszám párhuzamosan töltődnek. Ha mindkettő `null`, a gyorsítótárból (`ExamCenterCache_v1`) olvas. A vizsgajelentkezés módosítása (felvétel, leadás) **nincs** az appban, ez a modul csak olvas.

```json
// GET ExamRegistration/GetExamsList?request.termId=70635&sortAndPage.firstRow=0&sortAndPage.lastRow=100
{ "data": [
    { "subjectId": "<guid>", "subjectCode": "MAT101", "subjectName": "Analízis I.\t",
      "examList": [
        { "examId": "<guid>", "courseExamId": "<guid>", "examType": "Írásbeli",
          "fromDate": "2027-01-08T08:00:00", "toDate": "2027-01-08T13:00:00",
          "courseCode": "HNV_01", "strength": 17, "maxStrength": 36, "waitingStrength": 0,
          "examTutors": "Dr. Minta Anna", "examRooms": "A.AL.A01", "description": "",
          "examSignin": false, "uiDisplayState": { "type": 0, "reasons": [] } } ] } ],
  "notification": [] }

// GET ExamRegisteredExams/GetRegisteredExamsList (a sorok a registeredExamList alatt)
{ "data": [ { "subjectCode": "MAT101", "subjectName": "Analízis I.",
              "registeredExamList": [ { "examId": "<guid>", "fromDate": "2027-01-08T08:00:00",
                                        "toDate": "2027-01-08T13:00:00", "isWaiting": false } ] } ] }
```

## Üzenetek

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `Message/GetReceivedMessages` | `firstRow`, `lastRow`, `filterType=0` | az üzenetlista oldalanként 20 elem | `MailRequest.getMails` |
| `GET` | `Message/GetReceivedMessages` | `firstRow=0`, `lastRow=200`, `filterType=0` | az olvasatlanok számolása a lista alapján | `MailRequest.getUnreadMessagesAndAllMessages` |
| `GET` | `Message/GetUnreadedMessagesCount` | nincs | az olvasatlanok száma egyetlen egész számként | `MailRequest.getUnreadCountFast` (`ModernApi.fetchData`) |
| `GET` | `Messages/{messageId}/Posts` | nincs | az üzenet bejegyzései (`htmlText`) | `MailRequest._getPosts`, `openMail` |
| `POST` | `Messages/{messageId}/Posts/Processed` | törzs: `{"postIds": ["<olvasatlan postId>"]}` | olvasottnak jelölés | `MailRequest._markPostsRead`, `setMailRead` |

* A listaoldal `firstRow = (oldal - 1) * 20`, `lastRow = firstRow + 20`. A `lastRow` index, nem hossz.
* A válaszban **nincs összesített darabszám**. A végtelen görgetéshez szükséges összes üzenetszámot ezért csak a lista adja, így a főképernyő a `GetUnreadedMessagesCount`-ot használja az olvasatlanok számához, és a 200 soros listalekérést csak akkor, ha még nincs ismert összeg (vagy a gyors végpont nem elérhető). A háttérfeladat (mobilnet mellett fut) mindig előbb a gyors végpontot kéri, a listát csak tartalékként.
* Az olvasottnak jelölést a `GET Posts` **nem** végzi el. Csak a `POST Posts/Processed` nyugtáz, az app ezt küldi az `isRead != true` bejegyzések `postId`-jeivel. Az olvasott állapotot az app csak a sikeres válasz után frissíti, hiba esetén a szöveg olvasható marad, de "nincs szinkronizálva" jelzéssel. A válasz akkor hiba, ha nem 2xx, vagy `ErrorMessage` van benne, vagy `data == false`, vagy `data.isSuccessful == false`.

```json
// GET Message/GetReceivedMessages?firstRow=0&lastRow=20&filterType=0
{ "data": { "receivedMessages": [
      { "messageId": 123456, "senderName": "Tanulmányi Osztály", "subject": "Értesítés",
        "lastPostDate": "2026-12-10T09:15:00", "unreadedPostCount": 1,
        "hasAttachment": false, "isSystemMessage": false } ],
    "isCommunicationEnabled": true }, "notification": [] }

// GET Message/GetUnreadedMessagesCount
{ "data": { "count": 2 }, "notification": [] }

// GET Messages/123456/Posts
{ "data": { "posts": [ { "postId": "<guid>", "isRead": false, "htmlText": "<p>Szöveg</p>" } ] } }

// POST Messages/123456/Posts/Processed
{ "postIds": ["<guid>"] }
```

Az üzenet szövegét az app a bejegyzések `htmlText` mezőjéből rakja össze: HTML-ként `<hr>`-rel elválasztva, egyszerű szövegként a `<style>` blokk, a címkék és a `&nbsp;` eltávolításával. Az első hívás gyakran hidegindítás után lejárt tokennel fut, ezért az `openMail` hiba esetén egyszer megújítja a munkamenetet és újrapróbál.

## Pénzügyek

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `Transactions/GetStudentPreviousTransactions` | `sortAndPage.firstRow=0`, `sortAndPage.lastRow=50`, `sortAndPage.transferDate=desc` | korábbi tranzakciók | `CashinRequest.getAllCashins` |
| `GET` | `FinancialDataDashboard/GetCollectiveInvoices` | nincs | gyűjtőszámla egyenlege és számlaszáma (feltöltés oldal) | `NeptunExtrasApi.getCollectiveAccount` |
| `GET` | `Scholarship/GetScholarshipPayments` | `sortAndPage.firstRow=0`, `sortAndPage.lastRow=50` | ösztöndíjkifizetések az idővonalhoz | `HomePageState._fetchTimelineSources` (`lib/Pages/main_page.dart`), `parseScholarshipPayments` |
| `GET` | `FinancialItem/GetItemsToBePayed` | ugyanazok | befizetendő tételek az idővonalhoz és emlékeztetőkhöz | `_fetchTimelineSources`, `parseItemsToBePayed` (`lib/payments_timeline.dart`) |

A tranzakciókban a `sign == "-"` kifizetést (pl. ösztöndíj) jelent, ilyenkor az app az összeget negatívra fordítja (`CashinEntry.isPayout`). Az összeg `transactionValue`, egész számra kerekítve (a JSON szám lehet `int` vagy `double`).

```json
// GET Transactions/GetStudentPreviousTransactions?...
{ "data": [ { "transactionId": "<guid>", "transactionValue": 12500.0, "sign": "+",
              "transferDate": "2026-12-02T00:00:00", "transactionPayingType": "Kollégiumi díj",
              "transactionStatus": "Aktív" } ], "notification": [] }

// GET FinancialDataDashboard/GetCollectiveInvoices
{ "data": [ { "collectiveInvoiceBalance": 12500.0, "collectiveInvoiceCurrency": "HUF",
              "collectiveInvoiceBankAccount": "10032000-01426768-00000000" } ] }

// GET Scholarship/GetScholarshipPayments
{ "data": [ { "id": "<guid>", "name": "Ösztöndíj 2026. november", "amount": 30000.0,
              "currencyName": "HUF", "termName": "2026/27/1",
              "bankDate": "2026-11-05T00:00:00", "latestExecutionDate": "2026-11-05T23:59:59",
              "uiDisplayState": { "type": 1, "reasons": ["Teljesített"] } } ] }
```

A `FinancialItem/GetItemsToBePayed` mezői nem igazoltak élő válaszból, a feldolgozó több lehetséges nevet próbál (`amount`, `value`, `sum`, `totalAmount`, `remainingAmount`, határidőnek `paymentDeadline`, `deadline`, `dueDate`, ...), ezért ne építs a pontos alakjára.

## Időszakok

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `Periods/GetTerms` | nincs | félévek (`value`, `text`) | `PeriodsRequest.getPeriods` |
| `GET` | `Periods/GetPeriods` | `request.termId`, `sortAndPage.firstRow=0`, `sortAndPage.lastRow=50`, `sortAndPage.fromDate=asc` | egy félév időszakai | `PeriodsRequest.getPeriods` |

A legújabb félévnek gyakran még nincsenek időszakai, miközben a folyó félévé (pl. a vizsgaidőszak) már igen, ezért az app a **két legújabb** félévet kéri le és egyesíti. Az egyik félév hibája nem viszi el a másik sorait. A `periodsFromModernRows` a duplikátumokat (ugyanaz a név, kezdet és vég, mert Neptun képzésenként is listázza) eldobja. Üres vagy sikertelen eredménynél a gyorsítótár (`CachedPeriods_*`) jön.

```json
// GET Periods/GetPeriods?request.termId=70635&sortAndPage.firstRow=0&sortAndPage.lastRow=50&sortAndPage.fromDate=asc
{ "data": [ { "periodName": "Szorgalmi időszak",
              "fromDate": "2026-09-07T00:00:00", "toDate": "2026-12-18T00:00:00" } ],
  "notification": [] }
```

## Tantervi adatok és tárgyfelvétel-tervezés

Ezek a végpontok a szemeszter-tervezőt (`lib/semester_planner.dart`) és a tárgygráfot (`lib/subject_graph.dart`) táplálják. **Csak olvasnak**: a tárgyfelvétel (kurzusra jelentkezés) nincs megvalósítva az appban. A mezők Pannonról megfigyeltek (2026-12).

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `SubjectApplication/Terms` | nincs | tárgyfelvételi félévek (`value`, `text`, `isActualTerm`) | `SemesterPlannerRepository.loadTerms`, `SubjectGraphRepository.fetchCurriculumSubjects` |
| `GET` | `SubjectApplication/SystemParameters` | nincs | `isAllCourseTypeRequired` (kell-e minden kurzustípusból választani) | `SemesterPlannerRepository.loadAllTypesRequired` |
| `GET` | `Advancement/GetStudentCurriculumTemplates` | nincs | a hallgató tanterve (`curriculumTemplateId`, `curriculumTemplateName`) | `SemesterPlannerRepository._templateId`, `SubjectGraphRepository.loadOrSync` |
| `GET` | `SubjectApplication/Curriculum` | `subjectType=1`, `termId` | tantervsablonok listája (`value`), ha az előző nem adott | `SubjectGraphRepository.fetchCurriculumSubjects` |
| `GET` | `SubjectApplication/SchedulableSubjects` | `request.termId`, `request.subjectType=1`, `request.curriculumTemplateId`, `sortAndPage.firstRow`, `sortAndPage.lastRow` | az adott félévben felvehető tantervi tárgyak | `SubjectGraphRepository.fetchCurriculumSubjects` |
| `GET` | `SubjectApplication/GetSubjectsCourses` | `subjectId`, `termId`, `curriculumTemplateId`, `curriculumTemplateLineId` | egy tárgy meghirdetett kurzusai időpontokkal | `SemesterPlannerRepository.loadCourses` (`PlannerSubject.coursesPath`) |

A `fetchCurriculumSubjects` oldalanként `_curriculumPageSize` sort kér (legfeljebb `_curriculumMaxPages` oldalt), és abbahagyja, ha egy oldal rövidebb a méretnél. A tervező a kurzusokat szerényen kéri (`maxConcurrentCourseRequests` egyszerre, köztük szünet), és tárgykódonként gyorsítótárazza.

```json
// GET SubjectApplication/Terms
{ "data": [ { "value": "70635", "text": "2026/27/2", "isActualTerm": false } ] }

// GET SubjectApplication/SchedulableSubjects?request.termId=...
{ "data": [ { "id": "<guid>", "title": "Programozás II.", "code": "VEMISAB256PF", "credit": 6.0,
              "isCompleted": false, "isRegistered": false, "isInProgress": false,
              "requirementType": "Folyamatos számonkérés", "type": "Kötelező", "semester": 2,
              "termId": "<guid>", "curriculumTemplateId": "<guid>",
              "curriculumTemplateLineId": "<guid>" } ] }

// GET SubjectApplication/GetSubjectsCourses?subjectId=...
{ "data": [ { "id": "<guid>", "subjectId": "<guid>", "type": "Labor", "code": "INVE_08",
              "tutorName": "Minta Béla", "language": "magyar", "maxLimit": 20,
              "registeredStudentsCount": 0, "waitingStudentsCount": 0, "isFull": false,
              "isOnline": false, "room": "",
              "classInstanceInfos": [ { "startTime": "08:00", "endTime": "10:00", "dayOfWeek": 4,
                                        "dayOfWeekText": "Csütörtök", "rooms": "I.1.I104" } ] } ] }
```

Az előkövetelmény a `GetGeneralRequirements` válaszából jön: `requirementType == 1` az előkövetelmény, `0` a felvételi feltétel, és a `metaExpression` mező a szabályt kifejezésként adja (`NeptunRequirementExpression.prerequisiteTextFrom`). A `GetSubjectDetails.preRequirement` a tantervi tárgyaknál üres.

## Kérvények, kérdőívek, dokumentumok

Mindegyik a `NeptunExtrasApi._cachedListFetch`-en megy: a válaszsorokat általános `NeptunListItem` elemekké alakítja, és az utolsó sikeres eredményt eltárolja (`ExtrasCache_*`). Hálózat nélkül, régi API-nál és hiba esetén a tárolt listát adja.

| Metódus | Útvonal | Paraméterek | Használat | Dart |
| --- | --- | --- | --- | --- |
| `GET` | `RequestForm/GetStudentRequestFormTemplates` | `sortAndPage.firstRow=0`, `sortAndPage.lastRow=100`, `sortAndPage.templateName=asc` | beadható kérvénysablonok | `NeptunExtrasApi.getRequestTemplates` |
| `GET` | `RequestForm/GetSubmittedRequestForms` | `sortAndPage.firstRow=0`, `sortAndPage.lastRow=100`, `sortAndPage.submissionDate=desc` | beadott kérvények | `NeptunExtrasApi.getSubmittedRequests` |
| `GET` | `Questionnaires/GetQuestionnaires` | `firstRow=0`, `lastRow=100` | kitöltendő kérdőívek | `NeptunExtrasApi.getQuestionnaires(finished: false)` |
| `GET` | `Questionnaires/GetFinishedQuestionnaires` | `firstRow=0`, `lastRow=100` | kitöltött kérdőívek | `NeptunExtrasApi.getQuestionnaires(finished: true)` |
| `GET` | `DocumentContainer/GetDocumentsUploadedForStudent` | `sortAndPage.firstRow=0`, `sortAndPage.lastRow=100` | hivatalos dokumentumok (`DocumentKind.official`) | `NeptunExtrasApi.getDocuments` |
| `GET` | `DocumentContainer/GetDocumentsUploadedByStudent` | ugyanazok | a hallgató feltöltései (`uploaded`) | `NeptunExtrasApi.getDocuments` |
| `GET` | `DocumentContainer/GetTrDocuments` | `request.isOnlyCertificated=false`, `request.mustBeCertified=false`, `request.isOnlyLegalRemediableFilter=false`, `sortAndPage.firstRow=0`, `sortAndPage.lastRow=100` | TR dokumentumok (`tr`) | `NeptunExtrasApi.getDocuments` |

Kérvény beadása, kérdőív kitöltése, dokumentum letöltése és feltöltése **nincs** az appban. A dokumentumoknál csak a lista látszik, a fájl kérése a webes kliensben nincs rögzítve.

A kérdőívek válasza lehet tömb, vagy objektum `questionnaires` vagy `gridData` kulccsal, a feldolgozó mindhármat elfogadja. Az általános elemfeldolgozás (`_toItems`) mezőnevek listájából választ, ezért az egyes végpontok pontos alakja nem szigorú. Példa egy kérvénysorra, ahogy a feldolgozó várja:

```json
// GET RequestForm/GetSubmittedRequestForms (rövidítve)
{ "data": [ { "requestFormId": "<guid>", "templateName": "Kreditátviteli kérelem",
              "termName": "2025/26/2", "submissionDate": "2026-03-02T10:00:00",
              "statusName": "Elfogadva", "decision": "Elfogadva" } ] }
```

## Irányítópult-hírfolyam

A `NeptunFeed.fetch` (`lib/API/neptun_feed.dart`) három hívást indít párhuzamosan, és a hiányzókat kihagyja. A felhasználó a funkciót kikapcsolhatja (`UpcomingFeedEnabled`).

| Metódus | Útvonal | Használat |
| --- | --- | --- |
| `GET` | `Dashboard/GetTasks` | tennivalók határidővel |
| `GET` | `Tasks/GetDashboardExpiringTasksData` | hamarosan lejáró feladatok |
| `GET` | `Dashboard/GetNews` | hírek |

Mezőnevek tolerálva: a feladat neve `name`, `taskName`, `title`, ..., a határidő `deadLine`, `taskEndDate`, `deadline`, ..., az azonosító `unipollReportId`, `id`, `taskId`. A hír törzse `data`, `body`, `text`, ... és HTML-mentesítve jelenik meg. A mezők élő válaszból nincsenek igazolva.

## Régi API

Az alap URL a `<alap>/MobileService.svc`. Minden hívás `POST`, a törzs `UserLogin` és `Password` mezőket **mindig** tartalmaz (`LegacyNeptunClient._call`), kivéve a naptárat, ahol a hívó építi a törzset. A hibát az `ErrorMessage` mező jelzi. Dátumok `/Date(ms)/` alakúak (`LegacyNeptunClient.parseDate`).

| Útvonal | Extra törzsmezők | Válaszkulcs | Használat | Dart |
| --- | --- | --- | --- | --- |
| `/api/GetTrainings` | nincs | (csak az `ErrorMessage` hiánya számít) | bejelentkezés-ellenőrzés | `LegacyNeptunClient.tryLogin` |
| `/api/GetCalendarData` | `Time: true`, `Exam: true`, `startDate`, `endDate` (`/Date(ms)/`), `TotalRowCount: -1` | `calendarData` | órarend | `LegacyNeptunClient.calendar`, `CalendarRequest.getCalendarOneWeekJSON` |
| `/api/GetMarkbookData` | `CurrentPage: 1`, `filter: {TermID: 0}`, `TotalRowCount: -1` | `MarkBookList` | jegyek, félév nélkül egyben | `LegacyNeptunClient.markbook` |
| `/api/GetCashinData` | `TotalRowCount: -1` | `CashinDataRows` | fizetések | `LegacyNeptunClient.cashins` |
| `/api/GetPeriodTerms` | nincs | `PeriodTermsList` | félévek | `LegacyNeptunClient.terms` |
| `/api/GetPeriods` | `PeriodTermID`, `TotalRowCount: -1` | `PeriodList` | időszakok félévenként | `LegacyNeptunClient.periods` |
| `/api/GetMessages` | `CurrentPage`, `TotalRowCount: -1`, `MessageID: 0`, `MessageSortEnum: 0` | `MessagesList`, `NewMessagesNumber`, `TotalRowCount` | üzenetek | `LegacyNeptunClient.messages`, `unreadAndTotal` |
| `/api/SetReadedMessage` | `MessageID` (egész) | (csak `ErrorMessage == null`) | olvasottnak jelölés | `LegacyNeptunClient.setMessageRead` |

```http
POST /semtehw/MobileService.svc/api/GetMarkbookData HTTP/1.1
Host: host.sdakft.hu
Content-Type: application/json

{ "UserLogin": "ABC123", "Password": "<jelszó>", "CurrentPage": 1,
  "filter": { "TermID": 0 }, "TotalRowCount": -1 }
```

```json
{ "MarkBookList": [
    { "Completed": true, "Credit": 5, "SubjectName": "Analízis", "ID": 7,
      "Values": "Jeles (5)", "Signer": "Aláírva" } ] }
```

A régi API-nál nincs képzésváltás, tárgyrészletek, vizsgák, profil, kérvény, dokumentum, kérdőív, megajánlott jegy és tervező. Az üzenetek szövege a lista `Detail` mezőjében érkezik, a beágyazott CSS-szabályokat (`.cls{...}`) az app eltávolítja (`removeInlineStyles`).

## Nem hívott, de ismert útvonalak

Az `API-DOCS/endpoints.md` nem hívott útvonalai közül a kutatási jegyzetek szerint az alábbiak ígéretesek, de **nincsenek bekötve**, és az élő mintán üresek vagy `null` értékűek voltak: `Dashboard/GetAverages`, `RegistrySheet/GetStudentAverages`, `Curriculum/GetOptionalSubjectsSummary`, `Dashboard/GetUpcomingEvents` (a főképernyő kártyája 3 eseményt ad, az app Következő oldala 8 hetet fed le, ezért nem helyettesíthető). Új végpontot csak több intézményen igazolt alakkal köss be.
