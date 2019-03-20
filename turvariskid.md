1) sql injectionit kuritarvitamine, kuna meil on võimalik kasutajaid teha ja nende infot hoiustada andmebaasi ning samuti on meil retseptide otsimise funktsioon mis teeb päringuid andmebaasi
2) kolmanda osapoole javascripti väärkasutamine, häkker võib sisestada oma script tag'e meie tekstiväljadesse
3) pildi ülesalaadimine peab olema kehtestatud reeglitega, kuna me lubame kasutajatel pilte ülesse laadida siis peame olema kindalad, kasutaja saadab reeglitele vastava pildi mitte mingi muu faili, millega on võimalik häkkida
4) katkine autentimine, võib tekkida vigu nt: urli rida võib kuvada sessionid'd, salasõnad pole krüpteeritud (selleks vaja spring security korda saada)
5) samamoodi võib ka html injection juhtuda
6) kasutaja peab nägema ainult enda infot ja ei saa teiste infot näha kui muudab oma urli