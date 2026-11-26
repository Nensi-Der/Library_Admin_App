Sistemi i Menaxhimit të Bibliotekës

Aplikacion desktop në Java për menaxhimin e një biblioteke, i ndërtuar me Java Swing dhe JDBC. Projekt internship.

Sistemi organizon librat, autorët, kategoritë, anëtarët dhe proceset e huazimit dhe kthimit të librave, duke i ruajtur të dhënat në databazë dhe duke ofruar një ndërfaqe grafike për bibliotekarin.

Përmbajtja
Funksionalitetet
Teknologjitë
Arkitektura
Struktura e projektit
Databaza
Rregullat e biznesit
Custom exceptions
Instalimi dhe nisja
Si përdoret aplikacioni
Testimi
Dokumentacioni
Funksionalitetet
Moduli	Çfarë ofron
Libra	Shtim, përditësim, fshirje dhe listim i librave me titull, autor, ISBN, kategori, vit botimi dhe kopje.
Autorë dhe Kategori	CRUD për autorët dhe kategoritë e librave.
Anëtarë	Regjistrim dhe përditësim i anëtarëve të bibliotekës.
Huazime	Regjistrim i huazimit me anëtar, libër, datë huazimi, afat kthimi dhe status.
Kthime	Regjistrim i kthimit dhe përditësim automatik i disponueshmërisë së librit.
Disponueshmëria	Kontroll i kopjeve të lira dhe historik i huazimeve.
Kërkim dhe filtrim	Sipas titullit, autorit, ISBN-së, kategorisë, anëtarit ose statusit të huazimit.
Raporte	Libra të disponueshëm, libra të huazuar, huazime të vonuara dhe historiku i anëtarit.
Teknologjitë
Java (JDK 17 ose më i ri)
Java Swing për ndërfaqen grafike
JDBC me PreparedStatement për komunikimin me databazën
Databaza relacionale (p.sh. MySQL, PostgreSQL ose SQLite) dhe drejtuesi (driver) JDBC përkatës
JUnit për testet njësie
Build me Maven ose Gradle (sipas zgjedhjes së projektit)
Arkitektura

Aplikacioni ndahet në shtresa me përgjegjësi të qarta:

ui  →  service  →  dao  →  databaza
        ↑            ↑
      model  ·  util  ·  exception   (përdoren nga të gjitha shtresat)
Paketa	Përgjegjësia
model	Klasat e të dhënave: Book, Author, Category, Member, Loan, LoanStatus. Pa SQL dhe pa kod GUI.
dao	Qasja në databazë me JDBC dhe PreparedStatement: CRUD dhe query specifike. Pa rregulla biznesi.
service	Rregullat e biznesit, validimi, hedhja e exceptions dhe transaksionet (huazim/kthim).
ui	Paneli dhe dritaret Swing, eventet e përdoruesit dhe shfaqja e mesazheve. Nuk thërret kurrë DAO-të drejtpërdrejt.
util	Ndihmës të ripërdorshëm: DBConnection, Validator, DateUtil.
exception	Custom exceptions për rregullat kryesore të biznesit.
Struktura e projektit
library-management/
├── README.md
├── docs/
│   ├── Requirements.pdf
│   └── Class_Diagram.pdf
├── sql/
│   └── schema.sql
├── src/
│   ├── main/java/com/dominusoft/library/
│   │   ├── Main.java
│   │   ├── model/
│   │   │   ├── Book.java
│   │   │   ├── Author.java
│   │   │   ├── Category.java
│   │   │   ├── Member.java
│   │   │   ├── Loan.java
│   │   │   └── LoanStatus.java
│   │   ├── dao/
│   │   │   ├── GenericDao.java
│   │   │   ├── BookDao.java
│   │   │   ├── AuthorDao.java
│   │   │   ├── CategoryDao.java
│   │   │   ├── MemberDao.java
│   │   │   └── LoanDao.java
│   │   ├── service/
│   │   │   ├── BookService.java
│   │   │   ├── AuthorService.java
│   │   │   ├── CategoryService.java
│   │   │   ├── MemberService.java
│   │   │   ├── LoanService.java
│   │   │   └── ReportService.java
│   │   ├── ui/
│   │   │   ├── MainFrame.java
│   │   │   ├── BookPanel.java
│   │   │   ├── AuthorCategoryPanel.java
│   │   │   ├── MemberPanel.java
│   │   │   ├── LoanPanel.java
│   │   │   └── ReportPanel.java
│   │   ├── util/
│   │   │   ├── DBConnection.java
│   │   │   ├── Validator.java
│   │   │   └── DateUtil.java
│   │   └── exception/
│   │       └── (custom exceptions)
│   └── test/java
└── pom.xml  (ose build.gradle)
Databaza

Skema përbëhet nga pesë tabela:

authors(id, first_name, last_name)
categories(id, name UNIQUE)
books(id, title, isbn UNIQUE, publication_year, total_copies, available_copies, author_id FK, category_id FK)
members(id, first_name, last_name, email UNIQUE, phone, registered_on)
loans(id, member_id FK, book_id FK, loan_date, due_date, return_date NULL, status)

Marrëdhëniet: Author 1–N Book 
Category 1–N Book 
Member 1–N Loan 
Book 1–N Loan.

Rregullat e biznesit
Një libër huazohet vetëm nëse availableCopies > 0.
Huazimi zbret një kopje të lirë; kthimi e rrit atë. Të dyja ndodhin në një transaksion (commit ose rollback).
Statuset e huazimit: ACTIVE, RETURNED, OVERDUE. Një huazim është OVERDUE kur dueDate është para datës së sotme dhe libri nuk është kthyer.
Një huazim i kthyer nuk mund të kthehet përsëri.
ISBN-ja është unike dhe me format të vlefshëm; emaili i anëtarit është unik.
availableCopies nuk bëhet negativ dhe nuk kalon totalCopies.
Nuk fshihet autor, kategori, libër ose anëtar që ka të dhëna të lidhura (p.sh. huazime aktive).
Custom exceptions
Exception	Kur hidhet
NoAvailableCopiesException	Huazim kur nuk ka kopje të lira.
BookNotFoundException	Libri nuk ekziston.
MemberNotFoundException	Anëtari nuk ekziston.
DuplicateIsbnException	Regjistrim libri me ISBN që ekziston.
LoanAlreadyReturnedException	Kthim i një huazimi të kthyer.
ValidationException	Input i pavlefshëm.

Shtresa ui i kap këto exceptions dhe shfaq mesazhe të qarta për përdoruesin, pa stack trace.
