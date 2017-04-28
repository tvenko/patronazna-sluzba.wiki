-------------------------
# QUERYSET ZA DELOVNI NALOG
-------------------------

<b>user</b> - <b>OBVEZNO</b>, vrne delovne naloge za delavca (MS samo njene naloge, ...)

<i>sprejme:</i> osebna_sifra delavca

<b>dat</b> - 	vrne delovne naloge ustvarjene na tisti dan

<i>sprejme</i>: LLLL-MM-DD

<b>zac_dat</b> - vrne delovne naloge ustvarjene od tistega dneva naprej (exluzivno)

<i>sprejme</i>: LLLL-MM-DD

<b>konc_dat</b> - vrne delovne naloge ustvarjene do tega dneva (inkluzivno)

<i>sprejme<i>: LLLL-MM-DD

<b>vo</b> - vrne delovne naloge glede na vrsto obiska

<i>sprejme</i>: id vrste obiska

<b>izd</b> - vrne delovne naloge glede na izdajatelja delovnega naloga

<i>sprejme</i>: osebna_sifra delavca

<b>pac</b> - vrne delovne naloge glede na pacienta v delovnem nalogu

<i>sprejme</i>: st_kartice pacienta

<b>ms</b> - vrne delovne naloge, ki so dodeljeni doloceni patronazni sestri

<i>sprejme</i>: osebna_sifra delavec

<b>nms</b> - vrne delovne naloge, ki so dodeljeni nadomestni patronazni sestri
	
<i>sprejme</i>: osebna_sifra delavec

<h3>PRIMERI UPORABE:</h3>

Vrne vse delovne naloge, ki so bili ustvarjeni od 12.4.2017(ni vkljucen) in je vrsta obiska z id=1:

	http://localhost:8000/api/v1/dn/delovninalogi/?user=56722&zac_dat=2017-04-12&vo=1

Vrne vse delovne naloge, katerih pripadajoci obiski imajo nastavljeno nadomestno patronazno sestro z osebno sifro 12345:

	http://localhost:8000/api/v1/dn/delovninalogi/?user=56722&nms=12345

------------------
QUERYSET ZA OBSIKE
------------------

<b>user</b> - <b>OBVEZNO</b>, vrne delovne naloge za delavca (MS samo njene naloge, ...) 

<i>sprejme:</i> osebna_sifra delavca

<i>*pri MS vrne tako njene obiske, na katere je prvotno napisana in tiste, ki nadomesca</i>

<b>pdat</b> - vrne obiske, ki imajo predvideni datum na izbrani datum
	
<i>sprejme:</i> LLLL-MM-DD

<b>pzac_dat</b> - vrne obiske, ki imajo predvidene datume od izbranega datuma naprej (exluzivno)
	    
<i>sprejme:</i> LLLL-MM-DD

<b>pkonc_dat</b> - vrne obiske, ki imajo predvidene datume do izbranega datuma (inkluzivno)
	     
<i>sprejme:</i> LLLL-MM-DD

<b>ddat</b> - vrne obiske, ki imajo dejanski datum na izbrani datum
	
<i>sprejme:</i> LLLL-MM-DD

<b>dzac_dat</b> - vrne obiske, ki imajo dejanske datume od izbranega datuma naprej (exluzivno)
	    
<i>sprejme:</i> LLLL-MM-DD

<b>dkonc_dat</b> - vrne obiske, ki imajo dejanske datume do izbranega datuma (inkluzivno)
	     
<i>sprejme:</i> LLLL-MM-DD

<b>vo</b> - vrne obiske glede na vrsto obiska
	
<i>sprejme:</i> id vrste obiska

<b>izd</b> - vrne obiske glede na izdajatelja delovnega naloga, kateremu obisk pripada
	
<i>sprejme:</i> osebna_sifra delavca

<b>pac</b> - vrne obiske glede na pacienta
	
<i>sprejme:</i> st_kartice pacienta

<b>ms</b> - vrne obiske, ki so dodeljeni doloceni patronazni sestri
	
<i>sprejme:</i> osebna_sifra delavec

<b>nms</b> - vrne obiske, ki so dodeljeni nadomestni patronazni sestri
	
<i>sprejme:</i> osebna_sifra delavec

<b>opr</b> - vrne obiske, ki so ze/se niso opravljeni
	
<i>sprejme:</i> True/False (<b>obvezno z veliko zacetnico</b>)

<h3>PRIMERI UPORABE:</h3>

Vrne vse obiske, kjer je patronazna sestra, ki ima osebno sifro 999888777:

	http://localhost:8000/api/v1/obiski/obiski/?user=56722&ms=999888777

Vrne vse obiske, kjer ima izdajatelj delovnega naloga kateremu obisk pripada
osebno sifro 45678 in obisk se ni opravljen:

	http://localhost:8000/api/v1/obiski/obiski/?user=56722&izd=45678&opr=False

Vrne vse obiske med 9.4.2017(ni vkljucen) in 26.5.2017(je vkljucen) in kjer je vrsta obiska z id = 2:

	http://localhost:8000/api/v1/obiski/obiski/?user=56722&zac_dat=2017-04-09&konc_dat=2017-05-26&vo=2

