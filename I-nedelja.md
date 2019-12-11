# Urađeno
## RS_IMG - Biblioteka za rad sa slikama visokog nivoa
* Dodate dve osnovne klase `Image` i `Transformation`
* Implementacija klase `Image` sakrivena uz pomoć `pimpl` idioma.
* Implementacije klase `Transformation` (.cpp) se oslanjaju na implementaciju klase `Image`
* Biblioteka dodata kao integralni deo projekta, statički se povezuje sa ostatkom projekta `.a` (za sada dinamički sa opencv-om)
## OpenCV
### Imlementirane funkcije (zadnji deo) rs_img biblioteke u **opencv**-u:
* rotate
* flip
* cvtColor za Black&White
* convertTo za Brightness
* convertTo za Contrast
* Rect za Crop

## Plan za sledeću nedelju
### rs_image
* Unaprediti dodatno interfejs
* Istražiti koji međuformat koristiti za slanje slike QT biblioteci
### OpenCV
* imlementirati funkciju u opencv-u za negativ
## Dalji planovi
* Implementirati kontrolersku klasu koja će vršiti obradu zahteva korisnika koji su poslati kroz GUI.