Bucharest Vehicle Traffic Database

This database contains traffic records from Bucharest, collected using inductive-loop sensors embedded in the asphalt. An inductive-loop sensor system was implemented to measure traffic flow in Bucharest across specific traffic lanes (locations are listed in Annex 1). These sensors consist of coiled metal wires that act as transmitters. They operate on the principle of electromagnetic induction: when a metallic object—such as a vehicle—passes over the sensor, it causes a change in the frequency of an oscillator. The detection of a metallic object triggers a rising edge. A count is registered when the vehicle’s wheels pass over the sensor for the second time, corresponding to a falling edge.

The .xlsx file contains two worksheets:
1. "Bucharest traffic data" – Columns A and B contain the original data measured in Bucharest ("Time" and "VehicleFlow") at 15-minute intervals at the locations specified in Annex 1. The next two columns represent traffic flow per lane and traffic flow per second. A third column contains a traffic-light duration, randomly selected within the range of [20, 40] seconds. The column "The number of vehicles that passed during Time 2" represents the number of vehicles passing during the duration "Time 2" (calculated as: traffic flow × time; derived from the formula: traffic flow = number of vehicles / time). 2. Spreadsheet 2 ("Processed Bucharest traffic data") contains the processed data from Spreadsheet 1 (columns A:J). This includes the distribution of the previously calculated vehicle count across four travel directions (N, S, E, W), as well as other derived metrics: city occupancy level (a random value), imbalance between branches, allocated green-light duration, and the number of vehicles that departed during the green-light phase. These data were used to train a binary classifier that determines how to adjust the green-light duration (i.e., whether to increase or decrease it) based on actual traffic conditions.

Spreadsheet 2 serves as an example of data processing. If you prefer a different approach to utilizing the data, you may process the original data—found in columns A and B of the first spreadsheet—in a different way.


Annex 1
65 locations for inductive sensors in Bucharest

No	Road	SectionNo	From	To
1	B-dul- Dacia	4.1	Calea Victoriei - B.dul Dacia	Piata Romana
2	B-dul- Dacia	4.2	Calea Victoriei - B.dul Dacia	Piata Romana
3	Lascar Catargiu -> Magheru	6.1	Lascar Catargiu - Gh. Manu	Piata Romana
4	Lascar Catargiu -> Magheru	6.2	Lascar Catargiu - Gh. Manu	Piata Romana
5	Enescu	8.1	Dacia - Dorobantilor	Magheru - Ionescu - Enescu
6	B-dul-Dacia	8.1	Dacia - Dorobantilor	Piata Romana
7	Calea Victoriei	6.1	Calea Victoriei - B.dul Dacia	Calea Victoriei - Grivitei / Amzei
8	Enescu	8.2	Dacia - Dorobantilor	Magheru - Ionescu - Enescu
9	Calea Victoriei -> Dacia	6.1	Calea Victoriei - Manu street	Calea Victoriei - Moxa
10	Calea Victoriei -> Dacia	6.2	Calea Victoriei - Manu street	Calea Victoriei - Moxa
11	Calea Dorobantilor	6.1	Iancu de Hunedoara - Dorobantilor	Dacia - Dorobantilor
12	Splaiul Independentei->Opera	8.1	Halelor - Splaiul Independentei	Calea Victoriei-Splaiul Independentei(Opereta)
13	Calea Dorobantilor	6.2	Iancu de Hunedoara - Dorobantilor	Dacia - Dorobantilor
14	Balcescu -> Romana	2.1	Piata Universitati	Balcescu - Batistei
15	Splaiul Independentei->Opera	8.2	Halelor - Splaiul Independentei	Calea Victoriei-Splaiul Independentei(Opereta)
16	B-dul Carol -> Armeneasca	4.1	Piata Universitati	Piata Rosetti
17	for coordination with Victoriei	4.1	Calea Victoriei - Regina Elisabeta Avenue	Regina Elisabeta - Academiei
18	Regina Elisabeta -> Universitati	4.1	Calea Victoriei - Regina Elisabeta Avenue	Regina Elisabeta - Academiei
19	B-dul Regina Elisabeta -> Victoriei	8.1	Piata Universitati	Regina Elisabeta - Academiei
20	I. C. Bratianu -> Universitati	2.1	I. C. Bratianu - Corneliu Coposu	Bratianu av. - Coltei st.
21	I. C. Bratianu -> Universitati	2.2	I. C. Bratianu - Corneliu Coposu	Bratianu av. - Coltei st.
22	Bratianu -> Unirii	6.1	Piata Universitati	Bratianu av. - Coltei st.
23	Splaiul Independentei->P.ta Unirii	4.1	Calea Victoriei-Splaiul Independentei(Opereta)	BIR - Splaiul Independentei
24	Splaiul Independentei->P.ta Unirii	4.2	Calea Victoriei-Splaiul Independentei(Opereta)	BIR - Splaiul Independentei
25	link for sync	8.1	I. C. Bratianu - Corneliu Coposu	Halelor - Splaiul Independentei
26	Str.Halelor->Splai	8.1	I. C. Bratianu - Corneliu Coposu	Halelor - Splaiul Independentei
27	Bd. IC Bratianu->Universitate	2.1	I.C. Bratianu - Unirii Avenue	I. C. Bratianu - Corneliu Coposu
28	Str. Halelor->Coposu	4.1	BIR - Splaiul Independentei	I. C. Bratianu - Corneliu Coposu
29	B-dul Carol -> Universitati	8.1	Carol I avenue - calea Mosilor	Carol I Avenue - Calea Armeneasca
30	B-dul Carol -> Universitati	8.2	Carol I avenue - calea Mosilor	Carol I Avenue - Calea Armeneasca
31	link for sync	6.1	BIR - Splaiul Independentei	Splaiul Independentei - Unirii Avenue
32	Splaiul Independentei->Mitropolie	6.1	BIR - Splaiul Independentei	Splaiul Independentei - Unirii Avenue
33	Bd-ul Unirii->Casa poporului	8.1	I.C. Bratianu - Unirii Avenue	Splaiul Independentei - Unirii Avenue
34	link for sync	2.1	I.C. Bratianu - Splaiul Unirii	I.C. Bratianu - Unirii Avenue
35	Bd. IC Bratianu ->Pta. Unirii	2.1	I.C. Bratianu - Splaiul Unirii	I.C. Bratianu - Unirii Avenue
36	Bd. Unirii->Nerva Traian	4.1	Splaiul Independentei - Unirii Avenue	I.C. Bratianu - Unirii Avenue
37	D.Cantemir->Tineretului	6.1	I.C. Bratianu - Splaiul Unirii	Dimitrie Cantemir - Marasesti
38	Bd. Unirii->P.ta alba Iulia	4.1	I.C. Bratianu - Unirii Avenue	Unirii - Mircea Voda
39	Bd. Unirii->P.ta alba Iulia	4.2	I.C. Bratianu - Unirii Avenue	Unirii - Mircea Voda
40	Str Lucian Blaga->Str Mircea Voda	8.1	Unirii - Blaga	Unirii - Nerva Traian
41	B.dul Costantin Prezan	4.1	Piata Arcul de Triumf	Bd. C.Prezan - Aviatorilor(Charles de Gaulle)
42	Stefan Celmare	4.1	Stefan Cel Mare - Lizeanu	Stefan Cel  Mare - Calea Mosilor (Piata Obor)
43	B.dul Aviatorilor	6.1	Bd. C.Prezan - Aviatorilor(Charles de Gaulle)	Bd. Aviatorilor - Str. Ion Mincu
44	Lascar Catargiu	2.1	Lascar Catargiu - Gh. Manu	Victoriei Square
45	I. de Hunedoara -> St. Celmare	4.1	Victoriei Square	Iancu de Hunedoara - Roma Street
46	I. de Hunedoara	8.1	Iancu de Hunedoara - Roma Street	Victoriei Square
47	I. de Hunedoara -> Victoriei	8.1	Iancu de Hunedoara - Dorobantilor	Iancu de Hunedoara - Roma Street
48	Calea Victoriei -> Dacia	6.1	Victoriei Square	Calea Victoriei - Manu street
49	Gh Manu -> Occidentului	8.1	Lascar Catargiu - Gh. Manu	Calea Victoriei - Manu street
50	Gh. Manu	4.1	Calea Victoriei - Manu street	Lascar Catargiu - Gh. Manu
51	Lascar Catargiu -> Romana	6.2	Victoriei Square	Lascar Catargiu - Gh. Manu
52	Dorobantilor -> Stefan cel mare	2.1	Dacia - Dorobantilor	Iancu de Hunedoara - Dorobantilor
53	Dorobantilor -> Stefan cel mare	2.2	Dacia - Dorobantilor	Iancu de Hunedoara - Dorobantilor
54	I de Hunedoara -> St. Cel Mare	4.1	Iancu de Hunedoara - Roma Street	Iancu de Hunedoara - Dorobantilor
55	Stefan Celmare -> Obor	4.1	Iancu de Hunedoara - Dorobantilor	Stefan Cel Mare - Floreasca
56	Stefan Celmare -> Victoriei	8.1	Stefan Cel Mare - Barbu Vacarescu	Stefan Cel Mare - Floreasca
57	Stefan Celmare -> Obor	4.1	Stefan Cel Mare - Barbu Vacarescu	Stefan Cel Mare - Vasile Lascar
58	Stefan Celmare -> Victoriei	8.1	Stefan Cel Mare - Lizeanu	Stefan Cel Mare - Grozovici
59	B.dul Costantin Prezan	8.1	Bd. C.Prezan - Aviatorilor(Charles de Gaulle)	Piata Arcul de Triumf
60	Sos.Kiseleff	2.1	Piata Arcul de Triumf	Sos.Kiseleff- Str. Strandului
61	Sos.Kiseleff	9.1	Piata Arcul de Triumf	Sos.Kiseleff- Str. Strandului
62	Sos.Kiseleff	6.1	Piata Arcul de Triumf	Sos Kiseleff - Str. Docentilor
63	B.dul Dimitrie Cantemir	2.1	Dimitrie Cantemir - Tineretului	Dimitrie Cantemir - Radulescu Drumea
64	Sos.Kiseleff	5.1	Piata Presei Libere	Sos.Kiseleff - Capat linie tramvai41
65	Sos.Kiseleff	6.1	Piata Presei Libere	Sos.Kiseleff - Capat linie tramvai41
