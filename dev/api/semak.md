# Adatsémák

Ez a fájl a JSON alakokat és a hozzájuk tartozó Dart osztályokat írja le. A végpontonkénti mintaválaszok a [vegpontok.md](vegpontok.md) fájlban vannak, itt az a lényeg, hogy melyik mező hova kerül, és mire kell vigyázni.

{% hint style="warning" %}
A modern API mezői egy intézményből, egy Neptun-verzióról és egy fiókról származnak. A `null` itt azt jelenti, hogy "ezen a fiókon null volt", ami általában azt jelenti, hogy az intézmény nem tölti ki, nem azt, hogy a mező mindig üres. Minden mezőt `null`-biztosan olvass.
{% endhint %}

## Közös szabályok

| Téma | Szabály |
| --- | --- |
| Boríték | `{"data": ..., "notification": []}`. A `data` objektum vagy tömb. A `data` nélküli válasz "ez a build nem ismeri a végpontot" jelentésű. |
| Szám vagy szöveg | Az intézménytől függ, hogy egy szám számként vagy szövegként jön. A feldolgozók ezért egy `_int` jellegű segédet használnak (`int`, `num`, vagy `int.tryParse` a szövegre, vessző a tizedesjelnél is elfogadott). |
| Dátum (modern) | ISO 8601 szöveg időzóna nélkül (`2026-12-10T09:15:00`), helyi időként értelmezve. A tranzakciók, ösztöndíjak ugyanígy. |
| Dátum (régi) | `/Date(1700000000000)/`, ezredmásodperc. A `LegacyNeptunClient.parseDate` minden mást `0`-nak vesz. |
| Azonosítók | A modern API GUID-okat használ szövegként. A `value` mező a legördülőkben (`TakenSubjects/Terms`) lehet szám vagy GUID, az app mindig `toString()`-et hív rá. |
| Szóközök | A nevek gyakran tabulátorral vagy szóközzel vannak kitöltve (`"Analízis I.\t"`), ezért a feldolgozók `trim()`-elnek. |
| `uiDisplayState` | `{ "type": <szám>, "reasons": ["Teljesített"] }`. A tesztmintákban a `type` 0 folyamatban lévő, 1 kész, 2 törölt tételnél szerepel, de a jelentését az app csak a `reasons` szövegekkel együtt használja. A szövegek az intézménytől és a szerver nyelvétől függnek. |
| Lapozás | `sortAndPage.firstRow` és `sortAndPage.lastRow`. A `lastRow` index. Egy sor két oldalon is szerepelhet. |

## Intézmény és munkamenet

| Dart | Fájl | Mezők | JSON forrás |
| --- | --- | --- | --- |
| `Institute` | `lib/API/models.dart` | `Name`, `URL`, `Fallbacks` (lista, alapértelmezés üres) | `universityNameUrlPairs.json`: `Name`, `Url`, opcionális `Fallbacks` |
| `ElteAuthOutcome` | `lib/API/elte_outer_login.dart` | `status` (`ElteAuthStatus`), `accessToken`, `resolvedBaseUrl`, `outerLoginResponse`, `message`, `pendingSession`, `diagnostics`, `credentialsRefused` | az ELTE-folyamat eredménye, nem JSON |
| `EltePendingSession` | ugyanott | `cookies`, `twoFactorForm`, `twoFactorPageUri`, `fallbackBaseUrl`, `username` | memóriában, nem kerül lemezre |
| `ElteHtmlForm` | ugyanott | `action`, `hiddenFields`, `codeFieldName` | a portál HTML űrlapjából |

## Órarend: `CalendarEntry`

| Mező | Típus | JSON forrás (modern `GetCalendarEvents`) | Megjegyzés |
| --- | --- | --- | --- |
| `startEpoch` | `int` (ms) | `startDate` | helyi időként értelmezett ISO szöveg |
| `endEpoch` | `int` (ms) | `endDate` | |
| `location` | `String` | `rooms`, tartalék `room` | alapérték: `Nincs megadva` |
| `title` | `String` | `name`, tartalék `subjectName` | alapérték: `Ismeretlen` |
| `eventType` | `int` | `eventTypeId` | 0 óra, 1 vizsga, 1-nél nagyobb feladat |
| `subjectCode` | `String` | `courseCode` | alapérték: `-` |
| `teacher` | `String` | `courseTutor` | alapérték: `Nincs megadva` |
| `classInstanceId` | `String?` | `classInstanceId` | a `GetCourseDetails` kulcsa |
| `taskId` | `String?` | `id`, `taskId` vagy `midTermTaskId` | a `GetTaskDetail` kulcsa (`midtermTaskId` paraméter) |

A `isExam` és a `isTask` getter az `eventType`-ból számol. Az osztálynak két konstruktora van: a régi API-hoz az alapértelmezett (`CalendarEntry(start, end, loc, rawTitle, oldIsExam)`), és a modernhez a `CalendarEntry.fromModern`.

**Gyorsítótár-alak.** A `toString()` kilenc sort ír, `\n` elválasztóval: `startEpoch`, `endEpoch`, `location`, `title`, `eventType`, `teacher`, `subjectCode`, `classInstanceId`, `taskId`. A `fillWithExisting` visszaolvassa, és elfogadja a régi, `true` vagy `false` típusú negyedik mezőt is. A sorokból a sortörés cserélődik szóközre (`_sanitizeCacheField`).

**Régi API sajátosságai.** A régi naptár `start` és `end` mezői `/Date(ms)/` alakúak, a feldolgozó minden nem számjegyet kiszed. A konstruktor ezután **1 vagy 2 órát levon** az időből, attól függően, hogy a dátum nyári időszámítás alatt van-e (`Generic.isDaylightSavings`). A nyári időszámítás kezdete és vége a kódban rögzített (március 31 és október 27 az aktuális évben). A cím a nyers szövegből reguláris kifejezéssel bomlik tárgynévre, tárgykódra és oktatóra.

## Jegyek: `Subject`, `SemesterResult`, `SubjectDetails`

| Dart | Mezők | Megjegyzés |
| --- | --- | --- |
| `Term` | `id` (int), `termName` | csak a régi API használja (`PeriodTermsList`: `Id`, `TermName`) |
| `SemesterResult` | `termId`, `termName`, `subjects` | számított: `average` (kreditsúlyozott, csak 2 vagy nagyobb jegyekre), `averageOver30` (összeg osztva 30-cal, az ösztöndíjindex), `totalCredits`, `completedCredits`, `gradedCredits`, `gradeDistribution` |
| `Subject` | `completed`, `credit`, `id`, `name`, `grade`, `failState`, `subjectId?`, `termId?`, `requirementType`, `code` | a `subjectId` és `termId` csak a modern API-ból van meg |
| `SubjectDetails` | `requirementType`, `resultType`, `teacher`, `department`, `preRequirement`, `hoursPerWeek`, `hoursPerTerm`, `description`, `thematicsAvailable` | a `GetSubjectDetails` `data` objektumából |
| `ThematicsFile` | `bytes`, `fileName` | a PDF letöltésből |

A `SubjectDetails.fromJson` leképezése:

| Dart | JSON |
| --- | --- |
| `requirementType` | `requirementType` |
| `resultType` | `subjectResult.typeName` |
| `teacher` | `ownerPrintName` |
| `department` | `interiorOrganization` |
| `preRequirement` | `preRequirement` |
| `hoursPerWeek` | `classesPerWeek[]`: `courseType` kulcs, `classesPerWeek` érték |
| `hoursPerTerm` | `classesPerTerm[]`: `courseType` kulcs, `classesPerTerm` érték |
| `description` | `description` (HTML, a `plainText` szöveggé alakítja) |
| `thematicsAvailable` | `downloadSubjectThematicsEnabled == true` |

Az érdemjegy számítása modern API-nál a `MarkbookRequest._fetchSubjectGrade`-ban:

| Forrás | Eredmény |
| --- | --- |
| `subjectResult.resultValue` (szám) | ez a jegy |
| `subjectResult.resultName` (szöveg) | `jeles` 5, `jó` 4, `közepes` 3, `elégséges` 2, `elégtelen` 1, `megfelelt` 0 |
| `subjectResult.passed` | a `completed` mező |
| nincs `subjectResult`, `subjectStatus.statusText == "Teljesített"` | teljesített, `grade = 0` (pass/fail, az átlagot nem rontja) |

A régi API-ban a `MarkBookList` elemei `Completed`, `Credit`, `SubjectName`, `ID`, `Values` (jegy szövegként, pl. `Jeles (5)`), `Signer` (aláírás szövegként). A `parseTextToFailstate` az `aláírva` szóra 0-t, a `megtagadva` szóra 1-et ad. Régi API-nál a jegyek **félév nélkül, egyben** jönnek, ezért az app egyetlen `legacy` azonosítójú gyűjtőt képez.

**Gyorsítótár-alak (`Subject.toString`).** Tíz sor `\n`-nel: `completed`, `credit`, `id`, `name`, `grade`, `failState`, `subjectId`, `termId`, `requirementType`, `code`. Hat soros (régebbi) rekordokat a `fillWithExisting` elfogad, az utolsó négy mező ekkor üres. A `SemesterResult.toJson` a tárgyakat ezzel a szöveggel menti.

## Fizetések: `CashinEntry` és `TimelineItem`

`CashinEntry` (modern `Transactions/GetStudentPreviousTransactions`):

| Mező | JSON | Megjegyzés |
| --- | --- | --- |
| `ammount` (sic) | `transactionValue`, `sign` | egészre kerekítve, `sign == "-"` esetén negatív |
| `dueDateMs` | `transferDate` | |
| `comment` | `transactionPayingType` | alapérték: `Ismeretlen tranzakció` |
| `ID` | `transactionId` | alapérték: `ismeretlen_id` |
| `status` | `transactionStatus` | szövegesen megőrizve |
| `completed` | a státuszból | lásd lent |

A `completed` igaz, ha a `status` (kisbetűsítve) egy "lezárt" vagy "teljesített" lista eleme. A lista három nyelvű (magyar, angol, német). Példák lezártra: `törölt`, `érvénytelen`, `sztornó`, `visszavont`, `cancelled`, `void`. Teljesítettre: `teljesített`, `kifizetett`, `kiutalva`, `paid`, `approved`. A `isCancelled` külön jelzi a törölt jellegűeket, hogy a kártya meg tudja különböztetni a befizetettet a törölttől. A `statusLabel` az ismert szöveget az app nyelvére fordítja, az ismeretlent érintetlenül hagyja. A `isPayout` igaz, ha az összeg negatív (egyetemtől a hallgatóhoz érkező kifizetés).

A régi API-ban a `CashinDataRows` elemei: `amount`, `deadline` (`/Date(ms)/`), `appellation`, `ID`, `status_name`.

`TimelineItem` (`lib/payments_timeline.dart`): `id`, `title`, `amount`, `date`, `kind`, `term?`. **Előjel-konvenció**: pozitív összeg a hallgatóhoz **érkező** pénz (ösztöndíj), negatív a **távozó** (díj). Ez a `CashinEntry.ammount` fordítottja, ezért a `TimelineItem.fromCashin` megfordítja. A `TimelineKind` értékei: `received`, `scheduledIn`, `paidFee`, `dueFee`.

| Forrás | Leképezés |
| --- | --- |
| `Scholarship/GetScholarshipPayments` | összeg: `amount`, dátum: `bankDate`, tartalék `latestExecutionDate`, cím: `name` vagy `title`, félév: `termName`. A `uiDisplayState.reasons` törölt jellegű szövege kizárja a sort. A kész jelzés a `reasons` (`teljesített`, `kifizetett`, ...) vagy `uiDisplayState.type == 1`. |
| `FinancialItem/GetItemsToBePayed` | összeg: `amount`, `value`, `sum`, `totalAmount` vagy `remainingAmount` (szám vagy szóközös szöveg). Határidő a `paymentDeadline`, `deadline`, `dueDate`, `paymentDueDate`, `latestPaymentDate`, `latestExecutionDate` közül az első. Határidő nélküli sor "ma"-ra datálódik. |

## Időszakok: `PeriodEntry`

| Mező | Megjegyzés |
| --- | --- |
| `name` | modern: `periodName` (alapérték `Ismeretlen időszak`), régi: `PeriodTypeName` |
| `startEpoch`, `endEpoch` | modern: `fromDate`, `toDate`, régi: `FromDate`, `ToDate` |
| `partofSemester` | a félév sorszáma: modern API-nál mindig `1`, régi API-nál a legújabb félévé a legnagyobb szám |
| `isActive` | `start < most < end` |
| `type` | a névből: lásd lent |

A konstruktor a kezdetet a nap elejére igazítja, a végét **egy nappal kitolja** (az utolsó nap is számít), és van egy korrekció arra az esetre, ha a kitolt dátum 1 órakor kezdődik (`isOverflowedByOneDay`): ilyenkor egy napot visszavon.

A `PeriodType` leképezése a név alapján (kisbetűsítve, magyar és angol):

| Név (HU / EN) | `PeriodType` |
| --- | --- |
| `előzetes tárgyjelentkezés` / `preliminary course registration` | `timetableRegistration` |
| `jegybeírási időszak` / `grade entry period` | `gradingTime` |
| `bejelentkezési időszak` / `enrolment period` | `loginTime` |
| `megajánlott jegy beírási időszak` / `offered grade entry period` | `pregivenGradingAccepting` |
| `végleges tárgyjelentkezés` / `final course registration` | `timetableFinalization` |
| `kurzusjelentkezési időszak` / `course registration period` | `coursesRegistration` |
| `szorgalmi időszak` / `teaching period` | `nerdTime` |
| `vizsgajelentkezési időszak` / `exam registration period` | `examTime` |
| `beiratkozási időszak` / `registration period` | `signinTime` |
| bármi más | `none` |

Az egyezés pontos szövegre megy, ezért egy intézmény saját időszaknevei `none` típust kapnak. A névlista magyar és angol neveket ismer. Hogy a `SetLanguage` az időszaknevek nyelvét is átállítja-e, valódi fiókon még nem ellenőriztük.

## Üzenetek: `MailEntry`, `MailContent`

| Dart | Mező | Modern forrás | Régi forrás |
| --- | --- | --- | --- |
| `MailEntry` | `subject` | `subject` | `Subject` |
| | `detail` | helyőrző (`A szöveg letöltéséhez kattints ide...`), a tartalom külön jön | `Detail` (CSS nélkül) |
| | `senderName` | `senderName` | `Name` |
| | `sendDateMs` | `lastPostDate` | `SendDate` |
| | `isRead` | `unreadedPostCount == 0` | `!IsNew` |
| | `ID` | `messageId` (`toString()`) | `PersonMessageId` (`toString()`) |
| `MailContent` | `text`, `markedRead`, `html?` | a `posts[].htmlText` összefűzve | a lista `Detail` mezője |

A `MailEntry.toString()` JSON-tömböt ír (`[subject, detail, senderName, sendDateMs, isRead, ID]`). A `fillWithExisting` a régi, `\u0000`-val elválasztott formátumot is beolvassa.

## Képzések: `StudentTraining`

| Dart | JSON (elsőként talált kulcs) |
| --- | --- |
| `id` | `studentTrainingId`, `id` |
| `name` | `trainingName`, `name`, `title` |
| `code` | `code`, `trainingCode` |
| `level` | `trainingLevel`, `level` |
| `faculty` | `faculty`, `facultyName` |
| `enrolmentYear` | `enrolmentYear`, `admissionYear` |
| `isActual` | `actualStudentTraining`, `isActual` vagy `isSelected` igaz |

A `stableKey` a `KÓD|név` (nagybetűs kód, kisbetűs név), mert az azonosító bejelentkezésenként változik. A `resolveActive` sorrendje: a mentett kulcs egyezése, majd a kód egyezése, majd az `isActual`, végül az első elem.

## Profil és általános listák

| Dart | Mezők | Forrás |
| --- | --- | --- |
| `DetailRow` | `key`, `label`, `value` | egy címkézett sor |
| `StudentProfile` | `name`, `code`, `avatarBase64?`, `rows`, `documents` (sorok listájának listája), `bankAccount` | négy hívás összerakva |
| `CollectiveAccount` | `balance`, `currency` (alapérték `HUF`), `bankAccount` | `collectiveInvoiceBalance`, `collectiveInvoiceCurrency`, `collectiveInvoiceBankAccount` |
| `NeptunListItem` | `id`, `title`, `subtitle`, `dateMs`, `status`, `rows` | kérvények, dokumentumok, kérdőívek |

A `_extractRows` a JSON objektum **skaláris** mezőit olvassa, de csak azokat, amelyeknek a kulcsához van felirat a `_fieldLabels` táblában (magyar és angol), és kihagyja az `id`-ra végződő, a `guid`-ot tartalmazó, az `image` és az `avatar` kulcsokat. Új mező megjelenítéséhez ebbe a táblába kell felvenni a kulcsot (a kulcs kisbetűsítve, a betűkön és számokon kívül minden karakter nélkül). A `bool` értékek `Igen` vagy `Nem` szövegként jelennek meg, az ISO dátumok `YYYY.MM.DD.` alakban, a `size` és `fileSize` pedig `B`, `KB`, `MB` egységgel.

A `getProfile` a nevet így állítja össze: `name`, ennek hiányában `lastName firstName`, ennek hiányában `birthName`, végül a felhasználónév. A bankszámlaszám lehet sima szöveg vagy objektum (`bankAccountNumber` vagy `accountNumber`).

A `NeptunListItem` mezői a `_toItems` kulcslistáiból jönnek. Az `id` a talált azonosítóból és a sorszámból áll (`<id>-<i>`), hogy két azonos azonosítójú sor ne ütközzön.

## Vizsgák (`lib/exam_center.dart`)

| Dart | Mező és JSON |
| --- | --- |
| `ExamTerm` | `id` ← `value`, `name` ← `text` |
| `OfferedExam` | `examId`, `courseExamId`, `type` ← `examType` vagy `courseExamType`, `from` ← `fromDate`, `to` ← `toDate`, `courseCode`, `strength`, `maxStrength`, `waitingStrength`, `tutors` ← `examTutors`, `description`, `rooms` ← `examRooms`, `registered` |
| `ExamSubject` | `subjectId`, `subjectCode`, `subjectName`, `exams` ← `examList` (időrendbe rendezve) |
| `RegisteredExam` | `examId`, `courseExamId`, `subjectCode`, `subjectName`, `type`, `from`, `to`, `rooms`, `tutors`, `description`, `strength` (`strength` vagy `courseExamStrength`), `maxStrength` (`maxStrength` vagy `courseExamMaxStrength`), `isWaiting` |
| `ExamOverview` | `examsCount`, `isThereNowExamPeriod` |
| `ExamCenterData` | `terms`, `termId`, `subjects`, `registered`, `overview`, `fetchedAt`, `fromCache` |

A `registered` jelzés a `registered == true`, az `examSignin == true`, a nem üres `examSignInId`, vagy az `uiDisplayState.reasons` valamelyike (`felvéve`, `registered`, `signed up`) alapján igaz. A `maxStrength` `null` vagy 0 azt jelenti, hogy nincs létszámkorlát (`isFull` hamis, a felirat `strength/∞`). A `ExamCenterParser.markRegistered` a jelentkezési lista alapján is megjelöli a meghirdetett vizsgákat.

## Megajánlott jegyek

`OfferedGrade`: `id`, `subjectName`, `subjectCode`, `grade`, `deadline?`. Az alakot élő válaszból nem látták, ezért a feldolgozó minden mezőt több néven keres:

| Dart | Próbált kulcsok |
| --- | --- |
| `subjectName` | `subjectName`, `title`, `name` |
| `subjectCode` | `subjectCode`, `code` |
| `grade` | `result`, `grade`, `gradeValue`, `offeredGrade`, `value`, `text` |
| `deadline` | `deadline`, `deadLine`, `acceptDeadline`, `validTo`, `toDate` |
| `id` | `indexLineEntryId`, `id`, `offeredGradeId` |

A lista a válaszban lehet közvetlen tömb vagy objektum `offeredGrades`, `gridData`, `items`, `data`, `list`, `result` kulccsal, vagy az első tömb értékű mező. A dátum szám (másodperc vagy ezredmásodperc, a 10^11 küszöb dönt), `YYYY.MM.DD` pontozott szöveg, vagy ISO szöveg lehet. Az ismeretlen alakú elem nyers szövegként jelenik meg, és nem dob kivételt.

## Tervező és tárgygráf

| Dart | Mezők | JSON |
| --- | --- | --- |
| `PlannerTerm` | `id`, `text`, `isActual` | `value`, `text`, `isActualTerm` |
| `PlannerSubject` | `id`, `code`, `name`, `credits`, `semester`, `type`, `requirementType`, `isCompleted`, `isRegistered`, `isInProgress`, `termGuid`, `curriculumTemplateGuid`, `curriculumTemplateLineId` | `id`, `code`, `title`, `credit`, `semester`, `type`, `requirementType`, `isCompleted`, `isRegistered`, `isInProgress`, `termId`, `curriculumTemplateId`, `curriculumTemplateLineId` |
| `PlannerCourse` | `id`, `subjectId`, `code`, `type`, `tutor`, `language`, `maxLimit`, `registered`, `waiting`, `isFullFlag`, `isOnline`, `slots` | `id`, `subjectId`, `code`, `type`, `tutorName`, `language`, `maxLimit`, `registeredStudentsCount`, `waitingStudentsCount`, `isFull`, `isOnline`, `classInstanceInfos` |
| `ClassSlot` | `day` (1 hétfő ... 7 vasárnap), `start`, `end` (percek éjféltől), `room` | `dayOfWeek` (vagy a nap neve szövegesen), `startTime`, `endTime`, `rooms` |

A kurzus időpontjait a `classInstanceInfos` adja. Ha az üres, a `classInstanceTimeTableList` dátumozott elemeiből (`fromTime`, `toTime`) számol heti mintát. A `type` szövegű `Vizsgakurzus` kurzus csak vizsgához tartozik (`isExamOnly`). A kurzus akkor teli, ha az `isFull` igaz, vagy `maxLimit > 0` és a jelentkezettek száma eléri.

A `SubjectApplication/SchedulableSubjects` sorából a tárgygráf (`GraphSubject`) a `credit` vagy `credits` vagy `subjectCredit` vagy `creditValue` mezőt, és a javasolt félévhez a `recommendedTerm`, `suggestedTerm`, `recommendedSemester`, `semester`, `termNumber` mezők egyikét olvassa. A tervező kreditje lehet tört (`6.0`), a feldolgozók `round()`-dal egészre alakítják.

## Hírfolyam

| Dart | Mező | Próbált kulcsok |
| --- | --- | --- |
| `FeedTask` | `id` | `unipollReportId`, `id`, `taskId` |
| | `name` | `name`, `taskName`, `title`, `subject`, `subjectName`, `text`, `description` |
| | `deadline` | `deadLine`, `taskEndDate`, `deadline`, `dueDate`, `expirationDate`, `expiry`, `endDate`, `end` |
| | `type`, `subjectId` | `taskType` vagy `type`, `subjectId` |
| `FeedNews` | `title` | `title`, `subject`, `name`, `header`, `headline` (HTML nélkül) |
| | `body` | `data`, `body`, `text`, `content`, `message`, `description`, `html`, `shortData` (HTML nélkül) |
| | `date`, `id` | `date`, `created`, `publishDate`, `publishedAt`, `startDate`, `sendDate` és `id`, `newsId`, `messageId` |

A `FeedTask.isQuestionnaire` igaz, ha a `type` tartalmazza a `questionnaire` szót. Azonosító nélküli hír a cím, törzs és dátum hash-éből kap azonosítót.

## Intézményenkénti sajátosságok

| Téma | Mi történik | Hol |
| --- | --- | --- |
| BME és más fordított sorrendű listák | A `TakenSubjects/Terms` és a `Periods/GetTerms` egyes intézményeknél (például BME) a legújabbat adja elsőnek. Az app a félévnevet (`2025/26/2`, `2025/2026/1`, `2026-27-1`) évre és sorszámra bontja, és időrendbe rendezi (`NeptunTermOrder.sortOldestFirst`). Ha kevesebb mint két név értelmezhető, az eredeti sorrend marad. | `lib/API/models.dart`, `test/bme_compat_test.dart` |
| ELTE: lejárt munkamenet HTML-ben | Az ELTE lejárt munkamenetnél nem 401-et ad, hanem bejelentkező oldalra irányít, amit a kliens követ, így `200` jön HTML törzzsel. A `looksLikeHtmlPage` ezt felismeri, és munkamenet-megújítást indít. | `InstitutesRequest.looksLikeHtmlPage` |
| ELTE: bejelentkezés | külön portál, `guid`, `OuterLogin`. A feloldott `hallgatoN` gazdagép az intézmény URL. | [hitelesites.md](hitelesites.md) |
| Egyes szerverek weboldalt adnak JSON helyett | A `postRequest` felismeri, és `ErrorMessage`-et ad. Ez általában rossz URL jele. | `_APIRequest.postRequest` |
| Pannon: több csomópont | `neptun-ws01`, `neptun-ws03`. Egy halott csomópont lefagy, nem utasít el. | `InstituteFailover` |
| Semmelweis: hiányos TLS-lánc | a köztes tanúsítványt az app mellékeli | `lib/tls_certs_io.dart` |
| Óbudai Egyetem egyedi URL | a `/login` végződés levágódik | `lib/Pages/setup_page.dart` |
| Intézményenként más Neptun-build | néhány végpont (`Message/GetUnreadedMessagesCount`, `dashboard/creditprogress`) nem mindenhol létezik. A `ModernApi` megjegyzi és kihagyja. | `ModernApi.fetchData` |
| Részleges mezők | A `creditprogress` négy összegző mezője `null` lehet, az `Advancement/GetStudentCurriculumTemplates` `creditsRequiredNumber` mezője is. Csak a `completedCredit` és a `requiredCredit` megbízható. | `ProgressRequest.getRequiredCredits` |
| Tabulátoros nevek | a tárgynevek `\t`-ben végződhetnek | `ExamCenterParser`, `CalendarEntry` régi konstruktora |

A tesztek szándékosan kitalált adatot használnak. A valós válaszokat az `API-DOCS/schemas.md` mezőtérképként (érték nélkül) rögzíti.
