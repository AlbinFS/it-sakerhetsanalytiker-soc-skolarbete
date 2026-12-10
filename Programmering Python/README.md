# Programmering Python

Kurs: Programmering Python (ITS25)

Kod: [Python inlämning](Python%20inl%C3%A4mning) · Instruktioner: [README.txt](Python%20inl%C3%A4mning/README.txt)

## Om uppgiften

Uppgiften var att bygga ett eget interaktivt Python-program som kombinerar kursens koncept:
- if-satser och användarinteraktion med feedback
- listor eller dictionaries och loopar
- minst en klass med attribut och metoder (OOP)
- kommentarer som förklarar vad koden gör och varför

För VG krävdes dessutom ett grafiskt gränssnitt i Tkinter och **persistent data**, alltså att programmet sparar och läser data från fil.

## Mitt program: Sticky Notebook

Ett anteckningsprogram i stil med sticky notes, där varje anteckning är en egen flik. Det finns i två varianter:

| Fil | Beskrivning |
|---|---|
| [`Sticky_notebook.py`](Python%20inl%C3%A4mning/Sticky_notebook.py) | Vanlig Tkinter, som ingår i standardbiblioteket. Lägg till, ta bort och rensa anteckningar. |
| [`Sticky_notebook_custom.py`](Python%20inl%C3%A4mning/Sticky_notebook_custom.py) | Extra: samma program byggt med CustomTkinter för ett modernare utseende, med växling mellan mörkt och ljust läge. |
| [`notes.json`](Python%20inl%C3%A4mning/notes.json) | Anteckningarna sparas här och läses in när programmet startar. |

**Uppbyggnad**
- Klassen `Note` har ett id, en text och en metod för att uppdatera texten.
- Klassen `NoteApp` sköter gränssnittet: lägga till och ta bort flikar, rensa, numrera om, ge feedback till användaren och spara och läsa data.
- Anteckningarna sparas till JSON när programmet stängs och läses in igen vid nästa start.

## Kör programmet

```
python Sticky_notebook.py
```

Varianten med CustomTkinter kräver ett extra paket:

```
pip install customtkinter
python Sticky_notebook_custom.py
```

## Viktigaste lärdomar

- **OOP i praktiken:** att dela upp datan (`Note`) och gränssnittet (`NoteApp`) i olika klasser.
- **Persistent data med JSON:** hur programmet "minns" mellan körningar.
- **Ett bibliotek utanför kursen:** jag hade tid över och byggde en snyggare version med CustomTkinter, med teman och färghantering.

## Verktyg och tekniker

Python · Tkinter · CustomTkinter · JSON · OOP
