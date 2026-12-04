---
title: Workslop und die versteckten Kosten der KI-Nutzung
date: 2026-12-04 12:15:00 +/-0000
categories: [Strategie, KI]
tags: [ki, compliance, workslop] # TAG names should always be lowercase
image:
  path: https://picsur.kngstn.eu/i/cc21cb9a-de50-43a8-bfca-a62d7091b554.png
---

Ein Kollege schickt Ihnen einen Bericht von zehn Seiten. Er sieht gut aus, hat Gliederung, Zwischenfazits und eine Handlungsempfehlung. Nach einer Stunde Lesen stellen Sie fest, es steht nichts drin, was Sie wirklich weiterbringt. Also rufen Sie an, fragen nach, schreiben Teile selbst neu. Verbucht wird diese Zeit aber nirgends.

Für dieses Phänomen gibt es seit September 2025 einen Namen: Workslop. Gemeint sind damit KI-generierte Arbeitsergebnisse, die zwar nach guter Arbeit aussehen, aber inhaltlich nichts voranbringen. Der Aufwand für das Ergebnis sinkt beim Absender auf wenige Minuten. Die Zeit, die der Absender spart, geht beim Empfänger für Nacharbeit wieder verloren. Dieser Verlust taucht in keiner Auswertung auf.

Workslop ist aber kein Qualitätsproblem einzelner Mitarbeiter, sondern eher ein Messproblem. Solange Unternehmen nur messen, wie viel KI genutzt wird, sehen sie die wirklichen Kosten und Aufwände nie.

## Was die Studie gemessen hat

Den eigentlichen Begriff "Workslop" haben Forschende von BetterUp Labs und dem Stanford Social Media Lab geprägt, veröffentlicht im Harvard Business Review am 22. September 2025. Grundlage ist eine Online-Befragung von 1.150 Vollzeitbeschäftigten in den USA, die überwiegend am Schreibtisch arbeiten. Laut BetterUp haben 40 Prozent von ihnen im Vormonat Workslop erhalten. Die Bearbeitung eines einzelnen Falls kostete im Schnitt knapp zwei Stunden. Daraus errechnen die Autoren rund 186 US-Dollar pro Mitarbeiter und Monat, bei einem Unternehmen mit 10.000 Beschäftigten knapp 9 Millionen Dollar im Jahr.

Alle Zahlen beruhen auf Selbstauskünften und Schätzungen der Befragten, nicht auf gemessenen Arbeitszeiten. Und die knapp 9 Millionen lassen sich aus den 186 Dollar nur nachrechnen, wenn man ausschließlich die rund 40 Prozent der Betroffenen einbezieht, die die Studie nennt (0,4 × 186 × 12 × 10.000 ≈ 8,9 Millionen). Als validierte oder wirklich gemessene Größenordnung taugen die Werte für Ihr Unternehmen wahrscheinlich nicht, außerdem sind es Daten aus den USA. In Europa und ganz speziell in Deutschland kann es natürlich komplett anders aussehen. Nach meiner Erfahrung sind aber zwei Stunden Mehrarbeit pro Mitarbeiter und Monat durchaus eine valide Größenordnung, mit der man rechnen kann.

## Warum die Kosten beim Falschen entstehen

Beim Absender ist KI-Output billig, das ist ja das Verkaufsargument. Beim Empfänger beginnt aber die eigentliche Arbeit: prüfen, was stimmt, Kontext rekonstruieren, nachfragen, neu schreiben. Die Kosten wandern also vom Ersteller zum Empfänger, und genau dort schaut niemand hin.

Dazu kommt ein sozialer Effekt. Laut BetterUp verändert Workslop, wie Empfänger ihre Kollegen sehen. Ich beobachte außerdem, dass Kollegen die Ergebnisse von Mitarbeitern, die häufiger Workslop weitergeben, künftig misstrauischer prüfen. Dieser Prüfaufwand taucht in keiner Statistik auf, ist aber dauerhaft.

Ein dritter Punkt betrifft das Wissen im Unternehmen. Matthias Holweg und Thomas Davenport beschreiben in einem HBR-Artikel vom Juni 2026 unter dem Stichwort „Knowledge Decay“, wie minderwertige KI-Dokumente über Monate die interne Wissensbasis verschlechtern, bis Mitarbeiter internen Dokumenten grundsätzlich nicht mehr trauen. Ich kenne den Artikel nur aus der Berichterstattung von The Next Web. Dort wird auch angemerkt, dass das Konzept bislang nicht in kontrollierten Studien überprüft wurde. Ich lese es als plausible Hypothese, nicht als gesicherten Befund.

## Warum Nutzungszahlen in die Irre führen

Die meisten Einführungsprojekte berichten die Adoption, also aktive Nutzer, Anzahl der Prompts und erstellte Dokumente. Das sind alles Mengen auf der Absenderseite. Steigt die Nutzung und steigt gleichzeitig der Nacharbeitsaufwand, sieht das Dashboard Erfolg und die Bilanz einen Verlust.

Die Betroffenen werden es früher als das Controlling merken. Es landen mehr Rückfragen im Postfach, Reviews dauern länger, Entwürfe gehen öfter zurück. Nur steht dafür keine Spalte in der Auswertung bereit.

## Was Sie tun können

Die Gegenmaßnahmen sind unspektakulär. Sie setzen alle beim Empfänger an und machen aus gefühlter Mehrarbeit eine Zahl.

Beginnen Sie mit einer Definition, die jeder versteht. Workslop ist ein Ergebnis, das ich nachbearbeiten, klären oder neu machen musste, weil Inhalt, Kontext oder Begründung fehlten. Mit dieser Definition lässt sich ein Vorfall melden, ohne jemanden anzuklagen.

Messen Sie dann an der Stelle, an der die Kosten entstehen. Brauchbar sind drei Größen.

| Messgröße            | Frage dahinter                                                                   | Erhebung                             |
| -------------------- | -------------------------------------------------------------------------------- | ------------------------------------ |
| Rückläuferquote      | Wie viele Dokumente, Entwürfe oder Pull Requests gehen zur Überarbeitung zurück? | Ticket- oder Review-Status auswerten |
| Klärzeit pro Vorfall | Wie lange hat der Empfänger gebraucht, bis das Ergebnis nutzbar war?             | Kurze Wochenabfrage im Team          |
| Wiederholung         | Welche Teams oder Prozesse sind besonders oft betroffen?                         | Vorfälle nach Prozess markieren      |

Einmal pro Woche braucht es dafür nur eine Frage: „Wie viele Stunden haben Sie diese Woche damit verbracht, Ergebnisse von Kollegen zu klären oder nachzuarbeiten?“ Nach vier bis sechs Wochen haben Sie eine ungefähre eigene Größenordnung, die Sie nicht mehr aus US-Studien ableiten müssen. Multiplizieren Sie die Stunden mit einem internen Stundensatz, und die Kosten stehen erstmals in Euro auf dem Tisch. Als Beispiel: Sind es in einem Team mit 20 Personen im Schnitt eine halbe Stunde pro Person und Woche, bei 60 Euro Stundensatz, sind das rund 600 Euro pro Woche. Die Stunden sind angenommen, die Rechnung ist es nicht.

> Tipp: Starten Sie mit einem Team und einem Monat. Ziel ist keine genaue Zahl, sondern ein Beleg, dass das Thema Geld kostet. Das reicht, um die Diskussion von „gefühlt“ auf „gemessen“ zu bringen.
{: .prompt-tip }

Drittens braucht es eine Regel für den Absender. Führungskräfte sollten klare Leitplanken setzen und selbst vorleben, wie KI sinnvoll genutzt wird. Das heißt konkret: Wer ein Ergebnis weitergibt, hat es gelesen und verantwortet es, ganz gleich, wer es geschrieben hat. Ob KI beteiligt war, darf ruhig im Dokument stehen. Das ändert nichts an der Verantwortung, hilft dem Empfänger aber einzuschätzen, wie genau er prüfen muss.

Viertens lohnt sich ein Blick auf die Anwendungsfälle selbst. Ich vermute, dass Workslop vor allem dort entsteht, wo KI für Aufgaben genutzt wird, die der Absender selbst nicht beurteilen kann. Wer einen Bericht über ein Thema erzeugt, das er nicht versteht, kann auch nicht erkennen, was fehlt. Legen Sie deshalb fest, wofür KI eingesetzt wird und wo der Ersteller die Qualität prüfen kann. Mehr dazu, warum fehlende Anwendungsfälle ein Dauerthema bei der KI-Einführung sind, habe ich in „[KI Werkzeug gewechselt, Problem behalten](https://thomas-krampe.com/posts/ki_werkzeug-gewechselt-Problem-behalten/)“ beschrieben.

## Workslop zurückgeben

Geben Sie Workslop immer ohne Umwege zurück. Ein Ergebnis, das ohne Inhalt weitergereicht wurde, geht mit einer konkreten Rückfrage an den Absender zurück, statt stillschweigend vom Empfänger repariert zu werden. Sonst bezahlt dauerhaft der Kollege, der am gründlichsten arbeitet.

Wenn Sie wissen möchten, wie Sie die Rückläuferquote in Ihrer Microsoft-365-Umgebung sichtbar machen oder die Einführung von Copilot so aufsetzen, dass Anwendungsfälle und Qualitätsregeln von Anfang an feststehen, melden Sie sich gerne unverbindlich bei mir, zum Beispiel über [LinkedIn](https://www.linkedin.com/in/thomaskrampe). Ich freue mich auf Diskussionen. Die Quellen habe ich zur Referenz unten aufgeführt.

## Quellen

- [BetterUp Labs und Stanford Social Media Lab: Workslop (Studienseite mit Kennzahlen)](https://www.betterup.com/workslop)
- [Niederhoffer et al.: AI-Generated „Workslop“ Is Destroying Productivity, Harvard Business Review, 22.09.2025](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity)
- [The Next Web: Harvard Business Review warns AI „workslop“ is rotting companies from the inside, 20.06.2026](https://thenextweb.com/news/ai-workslop-knowledge-decay-harvard-business-review-productivity)
