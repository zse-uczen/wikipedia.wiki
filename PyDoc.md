# Narzędzie PyDoc

[Link](https://docs.python.org/3/library/pydoc.html)
## Instalacja

To narzędzie jest dostępne jako moduł do instalacji z managera pakietów pip przez twórców Python'a
``` bash
pip install pydoc

python3 -m pip install pydoc
```

## Użycie

Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:
``` bash
pydoc -w MojaKlasa

pydoc -w MojModul/MojaKlasa
```
Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:
``` bash
python3 -m pydoc -w MojaKlasa

python3 -m pydoc -w MojModul/MojaKlasa
```
## Wynik
![Zrzut ekranu z 2025-02-14 13-36-33](https://github.com/user-attachments/assets/66afd0d5-e8f8-4233-8e9f-baa665d92b7a)