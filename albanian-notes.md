# Albanian annotation rules for UNER

Final version, 21 December 2026.

These rules extend the UNER guidelines (https://www.universalner.org/guidelines/) to cases
they leave open in Albanian. The two annotators agreed them after a calibration round on 50
training sentences and extended them while labelling the AlbNER test set, correcting the
AlbNER training sentences, and labelling the second Albanian dataset (Albanian Wikipedia
passages and sentences from the Albanian UD treebanks). The same rules apply to both
datasets; where they are silent, the UNER guidelines apply. Most examples come
from the data, some in a different form; a few were added for illustration. Each name is
shown as [name]TYPE.

People, organizations and places are tagged PER, ORG and LOC. Nationalities and other
peoples, languages, and named events, periods and contests are tagged OTH during annotation;
OTH is not part of the UNER label set and is removed from the released files. Everything
else is left untagged.

## Names and titles

- A title before or after a name is left out, including Ottoman ranks and religious titles:
  Nënë [Tereza]PER, [Dervish]PER Pasha, [Ismail]PER Beut, [Konda]PER Bimbashi, [Ballëm]PER
  Sulltani, [Myrsel]PER Baba.
- A title in the middle of a name is part of it: [Hamid bëj Toptani]PER, [Ali Pashë
  Tepelena]PER.
- Honorary titles and epithets are not tagged, nor is a place name inside them: Hero Popullor
  të Shqipërisë, "apostull i shqiptarizmës". A nationality or language word inside an
  epithet is still OTH: "bilbil i gjuhës [shqipe]OTH".
- A capitalized title used alone as a person's byname is PER: [Haxhiu]PER for Haxhi Zeka. A
  lowercase title used alone is not tagged: sulltani, mbreti, valiu.
- Family names are PER: familjes fisnike të [Kastriotëve]PER. So are clans (fis) and their
  branches, as kin groups named after a family or ancestor: i fisit të [Berishës]PER, dega
  [Kryeziu]PER. A tribe that is a people or ethnic group is OTH, like a nationality: fisit
  [Kanli]OTH, fisi [Kanly]OTH.
- Gods and mythological figures are PER when capitalized and referring to one figure, as in
  the UNER guidelines ("God(PER)", "Thor's(PER) hammer"): [Zeusi]PER, [Perëndia]PER, and God
  as [Zoti]PER. Common nouns are not tagged: një zot, perënditë e lashta, and lowercase "zot"
  meaning lord or master.
- "X i/e/të Y": if Y is a person (a father, as in a patronymic, or "e" meaning "and"), these
  are two names: i biri i [Ademit]PER të [Murselit]PER, nga [Abdi]PER e [Murat bëj
  Toptani]PER. If Y is a place, it is one name: [Pirroja i Epirit]PER, Shën [Tereza e
  Kalkutës]PER.
- A name repeated in another script is tagged like the first form: Dragan Cuklev
  (maqedonisht: [Драган Цуклев]PER).

## Nationalities and languages

- Nationality and language words are OTH, as nouns and adjectives: deputet [shqiptar]OTH,
  profesori [gjerman]OTH, bashkësisë [shqiptare]OTH. This includes adjectives for continents
  and wider identities ([aziatik]OTH, [afrikane]OTH), words for the people of a named region
  or city ([mirditorët]OTH, [shkodranët]OTH, [kosovarë]OTH), and a script named by a
  language word (alfabetin [latin]OTH, alfabetit [cirilik]OTH). A region adjective is OTH
  also in the name of an animal or plant: rrëqebullit [iberik]OTH. A generic word for a kind
  of people is not tagged: malësorët (highlanders).
- Two nationality or continent words joined by a hyphen within one token are one OTH:
  marrëdhëniet [shqiptaro-greke]OTH, brigjet [afrikano-perëndimore]OTH. Words with anti-,
  pro- and similar prefixes are not tagged: antigreke, proitaliane.
- Jews are a people and OTH: [hebrenjtë]OTH, [jehudë]OTH. Religious groups are not tagged,
  including groups within a people (popullsia Haredi), nor are followers of a political
  ideology (okupatorëve nazi-fashistë).
- Language families, branches and dialects are not tagged: gjuhët romane, familja
  indo-evropiane, dialekti gegë. A word for a people is still OTH even if it also names a
  language family or dialect: popujt [sllavë]OTH, një fis [indo-evropian]OTH.
- Inside an organization's name, these words are part of the ORG span: [Lidhjes Shqiptare
  të Prizrenit]ORG.
- "Osman" ("Ottoman") is a nationality adjective: "administrata osmane" works like
  "administrata greke". On its own it is OTH: administratën [osmane]OTH, ushtrinë
  [osmane]OTH, oborrin perandorak [osman]OTH. Inside a name it is part of that name's span:
  [Perandorisë Osmane]LOC, [Kuvendin Osman]ORG.

## Places and states

- A lowercase descriptor before or after a place name is not part of it: vilajetit të
  [Janinës]LOC, lumit [Nil]LOC, [Greqinë]LOC antike, rrugës [Trans-kanadeze]LOC. A
  capitalized one is: [Shqipëria e Jugut]LOC, [Evropa Lindore]LOC. Geographic and building
  words followed by a genitive name are the exception (see below).
- A place followed by the larger place it lies in gives two names, as UNER tags consecutive
  places separately: [Lozanë]LOC të [Zvicrës]LOC, [Përmet]LOC i [Gjirokastrës]LOC, lagjen
  [Palorto]LOC të [Gjirokastrës]LOC. The one-name reading of "X i/e/të Y" applies to persons
  only. A place whose own name contains i/e/të is one name, since its first word alone is
  not the place's name: [Gur i Hasit]LOC, [Krushë e Madhe]LOC.
- Two places joined by a hyphen within one token are one LOC, as the token cannot be split
  (UNER's "Champaign-Urbana(LOC)"): linja [Durrës-Bari]LOC. When the hyphen is a separate
  token, they are two names (UNER's "Oslo(LOC)-Bergen(LOC)"). Two places joined by "dhe" as
  the official name of one unit are one LOC: [Kosovë dhe Metohi]LOC.
- "Perëndimi" and "Lindja", capitalized as regions, are LOC: [Perëndimi]LOC. Lowercase, as
  directions, they are not tagged: në perëndim të [Perandorisë Bizantine]LOC.
- A front or theatre of war named as the area where something happens is LOC: në [Frontin
  Lindor]LOC. The war itself is OTH.
- An administrative word (rreth, qark, komunë, bashki, fshat, qytet; historically vilajet,
  sanxhak, ejalet, kaza, pashallëk, shehër, prefekturë, krahinë; the church units ipeshkvi
  and dioqezë) is left out even when capitalized or followed by a genitive: Rrethin
  [Tropojë]LOC, vilajetit të [Janinës]LOC. This is a deliberate exception to the geographic
  and building rules below: the word names the kind of administrative unit, not part of the
  place's own name. The same applies in a foreign-language form, so that both forms of one
  name are tagged alike: Kantoni [La Courneuve]LOC (frëngjisht: Canton de [La
  Courneuve]LOC).
- A geographic word (mal, liqen, gji, lum, det) followed by a genitive name (i/e/të + name)
  is part of the name, in any case: [mali i Golikut]LOC, [Gjiri i Vlorës]LOC, [Liqeni i
  Ohrit]LOC, [Malin e Zi]LOC. The genitive alone ("Golikut", "of Golik") is not the name of
  the place, as in the UNER guidelines' "The Gulf of Mexico(LOC)". Followed by a plain name,
  the word is left out: detin [Adriatik]LOC, lumit [Nil]LOC, lumenjve [Drin]LOC. When
  several names share one geographic word, the first takes the word and the others are
  tagged alone: [gjiri i Drinit]LOC, i [Lalzit]LOC dhe i [Vlorës]LOC. Other words (grykë,
  luginë, bregdet, zonë) follow the general rule: gryka e [Bunës]LOC, bregdetit [Jon]LOC.
- A geographic word followed by an adjective, together naming one place with no other name
  in it (an island group, a mountain range, a peninsula), is one span: [ishujt jonianë]LOC,
  [Alpet shqiptare]LOC, [gadishullin grek]LOC. The adjective is not tagged on its own. A
  descriptive adjective after a place name stays out: [Italinë]LOC veriore.
- A common noun given as another name for a place, with no proper name in it, is not
  tagged: Delta e Nigerit ose Lumenjve.
- Buildings are LOC. A building word (kala, kështjellë, kishë, katedrale, xhami, teqe,
  manastir, port, spital, varreza, urë, pallat, muze, mulli) followed directly by a genitive
  name is one LOC, in any case, as for geographic words: [kalanë e Gjirokastrës]LOC, [porti
  i Durrësit]LOC, [kishën e Shën Mërisë]LOC, [teqenë e Frashërit]LOC, [Kalaja e
  Rozafës]LOC, [Mulliri i Haxhi Zekës]LOC. The place meant is the building, not the town or
  saint in its name, and UNER tags the whole name, never a nested part ("University of
  Washington St. Louis(ORG)", "Church of the Ascension(LOC)"). Followed by a plain name, the
  word is left out: xhamisë [Ortaj]LOC. A capitalized descriptor stays in the span: [Xhamia
  e Plumbit]LOC. These are not named buildings: a person's house (shtëpia e [Taq
  Budës]PER); a description, with an adjective or common noun between the building word and
  the name (porti detar i [Durrësit]LOC, varrezat e dëshmorëve të [Shkodrës]LOC); a plural
  meaning several places (muzetë e [Shqipërisë]LOC, portet e [Shqipërisë]LOC). A plural that
  names one group (an island group, a mountain range) is one place, as is a noun plural in
  form but meaning one place: [varrezat e Kererit]LOC. A museum, library or school is LOC
  as a place and ORG as an institution (see Organizations), with the same span.
- A place named by a quoted phrase is LOC, the whole phrase without the quotes: te "[Parku i
  dëshirave]LOC".
- Countries and historical states are LOC: në kohën e [Perandorisë Osmane]LOC. Their full
  name is one span with the word for the kind of state, also in another language: [Mbretëria e
  Norvegjisë]LOC, [Knezhevina Serbia]LOC (Principality of Serbia, a book title naming the
  state). A bare word for a kind of state (mbretëria, principata, republika, perandoria) is not
  tagged when it is lowercase or capitalized only because it starts the sentence, like the bare
  generic nouns for bodies (see Organizations): Mbretëria aneksoi [Cornouaille]LOC, for a
  kingdom introduced as "një mbretëri". Capitalized inside a sentence it is a short name of
  one state and LOC, like [Lidhja]ORG: [Perandorisë]LOC for the Austrian Empire,
  [Republikën]LOC e vonë for the Roman Republic.
- A state is ORG when it acts as a government: it declares, appoints, replies, cooperates
  with other states, supplies arms, belongs to an alliance, or carries out executions or
  punishments. [Greqia]ORG shpalli luftë, bashkëpunoi me [Italinë]ORG, u pajis me armë nga
  [Italia]ORG, [Rumania]ORG ishte anëtare e aleancës, [Franca]ORG kishte përdorur prerjen e
  kokës. The sides of a war are ORG: lufta e [Greqisë]ORG me [Turqinë]ORG. Otherwise it is
  LOC, as the guidelines choose the literal meaning when in doubt: a place, a target, or the
  state a person serves (oficer i [Perandorisë Austro-Hungareze]LOC).
- A city is LOC when it stands for its people, for example when it welcomes or mourns
  someone, and ORG only when its administration acts (decides, announces, grants), as in the
  UNER guidelines' "Boston(ORG) announced yesterday that mask restrictions would be lifted".
- A continent is LOC even when it stands for a group of states, as it has no government to
  act: [Azia]LOC.
- A place name standing for an unnamed body that met there stays LOC (the literal meaning):
  vendimet e [Beratit]LOC. When the body is named, it is ORG: [Kongresi i Beratit]ORG.

## Organizations

- A named institution or body is ORG: deputet [shqiptar]OTH në [Kuvendin
  Osman]ORG.
- A named assembly, congress, conference or summit is ORG, also as a dated meeting:
  [Kuvendin e Parë të Dibrës]ORG (1878), [Konferencën e Paqes]ORG, [Kongresin e
  Beratit]ORG, [Samiti i Pragës]ORG. A place inside its name is not tagged separately
  (Dibrës, Beratit). An assembly that is described rather than named is not tagged: kuvendi
  i parë i [Lidhjes]ORG (the League's first meeting), kuvendi i shpalljes së pavarësisë. It
  is ORG only under its name: [Kuvendi i Vlorës]ORG.
- An acronym or abbreviation for a body is ORG: [BE]ORG, [OSBE]ORG, [SHIK]ORG. An acronym for
  a place is LOC: [SHBA]LOC. An abbreviation of a generic noun for a body is not tagged: P.
  (Plenumi).
- A treaty is ORG when it means an alliance with members ([Pakti Ballkanik]ORG). As a
  document it is not tagged as a whole, but a name inside it is (see Events, documents and
  awards): Traktati i [Londrës]LOC.
- A newspaper or magazine is ORG as an organization, for example someone's employer:
  gazetar në gazetën e përditshme [Zëri i popullit]ORG. As a publication it is not tagged,
  including when someone publishes or edits it: botues i revistës Horizonti. When it publishes
  or translates something itself, it acts as an organization and is ORG: i botuar nga gazeta
  "[Çelësi]ORG".
- A capitalized fixed name of one specific body is ORG, even without a proper noun: [Akademia
  e Shkencave]ORG, [Gjykata Kushtetuese]ORG, [Fakulteti i Filologjisë]ORG, [Zyra e
  Shtypit]ORG. A lowercase description is not tagged: zyra e përkthimeve. UNER tags "named
  collections of people", so what counts is that the phrase names one body. A named section
  or company within an institution is ORG, like a faculty within a university: ansamblit të
  [Teatrit të Kombësive]ORG ([Drama Shqipe]ORG). When an institution's name ends with a
  quoted name it is named after, only the institution part is tagged: [Instituti i Kulturës
  Popullore]ORG "Naim Frashëri".
- When only a generic word for the kind of body comes before a name in quotes (shtëpia
  botuese, gjimnazi, liceu, qendra spitalore, çeta), capitalized or not, only the quoted name
  is tagged: shtëpia botuese "[Mihal Duri]ORG", "[8 Nëntori]ORG", gjimnazin "[Zosimea]ORG",
  Liceun "[Jordan Misja]ORG". It takes the type the institution has in the sentence, as for
  schools below: vijnë në Qendrën Spitalore "[Nënë Tereza]LOC". A named military or partisan
  unit is ORG, since UNER tags any named collection of people: çeta partizane "[…]ORG". When
  the words before the quotes are a full name of their own, the rule above applies instead.
  A name given to a body in quotes is ORG too: mori emrin "[Parlament]ORG".
- Product names are not tagged. A company name is still ORG when it means the company
  itself, as in the UNER guidelines' example "[Nike]ORG has confirmed the new shoe sizes".
- A school, college or other institution that someone attends, teaches at or works for is
  ORG, keeping the institution word when a genitive name follows: [kolegji i Shën
  Adrianit]ORG, [gjimnazin e Gjirokastrës]ORG, [gjimnazi i Korçës]ORG, profesor në [Shën
  Adrian]ORG. Where something is only kept or located, the same place is LOC: dorëshkrimet
  ruhen në [Bibliotekën Kombëtare]LOC, [Bibliotekën e Vatikanit]LOC. This is UNER's own
  distinction ("She worked for Theater Cafe(ORG), but they met at the Cafe Love(LOC)"). The
  span starts at the institution word: shkollën e [seminarit të Qestoratit]ORG. When the
  genitive is the owner rather than a place or saint the school is named after, only the
  owner is tagged, as with a person's house: kolegjin e [Shoqërisë Biblike]ORG.
- A common noun describing whichever body holds a role is not tagged, even when capitalized:
  Qeveria [shqiptare]OTH, qeverinë xhonturke, konsulatës [britanike]OTH, komisioneve
  hetimore. "The government" or "the council" is a description, not a name.
- "Qeveria X" and similar phrases are ORG when X identifies one particular government or
  body: [Qeverisë së Vlorës]ORG, [Qeverisë Mbretërore]ORG (Zog's Royal Government). They
  are not tagged when X only says whose it is: Qeveria [Italiane]OTH, Qeveria
  [shqiptare]OTH. A bare generic noun for a body (qeveri, komision, këshill, komitet,
  kabinet, komandë) is not tagged even when capitalized, since only the context identifies
  the body: Komisionit, qeverisë, Këshilli. Nor is a general term for a kind of unit: trupa
  Spetsnaz. An established short name of one body is not generic and is ORG: [Lidhja]ORG for
  the League of Prizren, [Porta]ORG for the Ottoman government (the building is LOC:
  përballë [Portës së Lartë]LOC). A government named after its leader is one ORG span:
  [qeveria Noli]ORG, [qeveria Vlora]ORG.
- A church as an institution is ORG, also in lowercase: [Kishës Ortodokse]ORG, [kishën
  katolike]ORG (the Catholic Church), as one body that persists over time, unlike "the
  government". A church in general is not tagged: kishën e parë. A church building is a
  place (see Places and states).
- Members of a religious order are not tagged (jezuitët, domenikanët); the order named as a
  body is ORG: [Urdhri Jezuit]ORG.
- Religions and their followers are not tagged: ortodoksët, protestantët, bektashinjtë.
  "Osman", by contrast, is a nationality word (OTH).

## Events, documents and awards

- Named historical events (wars, battles, uprisings) are OTH, the whole name as one span:
  [Luftës së Dytë Botërore]OTH, [Betejën e Torviollit]OTH. Spans do not nest, so a name
  inside an event is not tagged separately. Assemblies, congresses, conferences and summits
  are ORG (see Organizations).
- A battle or siege named after its place is OTH as one span in any case, since Albanian
  often writes such names in lowercase: [betejën e Slivovës]OTH, [rrethimit të
  Shkodrës]OTH. An event known only by its year is a name when capitalized ([Kryengritja e
  1911]OTH) and an untagged description in lowercase: revolucioni i 1908, kryengritjet e
  1910. A general description of fighting is not an event name, and the place in it is
  tagged: lufta për mbrojtjen e [Krujës]LOC, aksionin e [Gjakovës]LOC. A work titled after
  an event follows the rule for titles: "Rrethimi i [Shkodrës]LOC" (Barleti's book).
- Named festivals and contests are OTH, including sports competitions under a full or
  established short name: festivalin e [Kënga Magjike]OTH, [Euro 2016]OTH, [Conference
  League 2022–23]OTH, edicionet e [Serisë A]OTH, edicioni i 57të i [Kupës]OTH (the Albanian
  Cup). A song or other work entered in a contest follows the rule for titles.
- Named movements and periods, including a dynasty named as a period, are OTH when
  capitalized, the whole name as one span: [Reformacioni]OTH, [Rilindja Italiane]OTH, në
  [Dinastinë Yuan]OTH. In lowercase they are descriptions and not tagged: lëvizja
  studentore. A revolution or uprising known by a fixed name is OTH even if part of it is
  lowercase.
- Phrases describing a political change rather than naming an event are not tagged:
  Triumfin e Legalitetit ("the triumph of legality", Zog's return in 1924), Pavarësia (as in
  Dita e Pavarësisë, 100-vjetori i Pavarësisë).
- Documents, awards, titles of works, and newspapers or magazines as publications are not
  tagged as a whole. A name inside them is tagged when it refers to that person or place, as
  in the UNER guidelines' "Becoming John Malkovich(PER)": Traktati i [Londrës]LOC (the city
  where it was signed), "Lahuta e [Malcís]LOC" (the region). It is not tagged when the thing
  is only named after someone, as with the guidelines' "a Matisse" for a painting: Çmimin
  Nobel, Alfabeti i Elbasanit, Shpella e Platonit (the allegory), and a theatre named after
  a person even where the sentence reads like a place (Akademia e Teatrit në Sundukyan).
  Deklaratës së Pavarësisë has no name in it. Quotation marks stay outside the span.
- Calendars, laws of nature, theories, and adjectives formed from a person's name are not
  tagged: Kalendari Julian, sistemi Kopernikan, fizika Ajnshtajniane.
- Names of ships, trains and other vehicles are not tagged: vapori "Regele Carol".

## Span boundaries

- Linking articles (i, e, të, së) inside a name are part of the span: [Lidhjes së
  Prizrenit]ORG.
- Inflected forms are tagged as they appear: [Korçës]LOC.
