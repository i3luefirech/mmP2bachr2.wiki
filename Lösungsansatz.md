# Lösungsansatz
## Windows
### Globale Mausevents
Die Mausevents konnten wie geplant über einen einfachen Hook erledigt werden.
Dieser Lösungsansatz hat von Anfang an geklappt.

Beispiel:

    DWORD CALLBACK Thread(LPVOID pVoid)
    {
        // activate hook
        hook=SetWindowsHookEx(WH_MOUSE_LL, LowLevelMouseProc, hInst, 0);
    
        Mainmouse->run();
    
        UnhookWindowsHookEx(hook);
        return 0;
    }

Die einzigen Schwierigkeiten welche aufgetaucht sind waren das umziehen des Testcodes aus der main Funktion in eine eigene Klasse. Zum teil mussten statische und globale Helfer-Funktionen eingesetzt werden.

Beispiel:

    LRESULT CALLBACK LowLevelMouseProc(int nCode,WPARAM wParam,LPARAM lParam){
        Mainmouse->LowLevelMouse(nCode,wParam,lParam);
        return (::CallNextHookEx(hook,nCode,wParam,lParam));
    }

### Mausfunktion
Die Mausfunktionen liesen sich auch mehr oder weniger "straight forward" implementieren.
Es kamen drei Techniken zum Einsatz:

SetCursorPos der Windows API, wurde verwendet um die Maus zu positionieren

    void realmouse::setpos(int x, int y) {
        SetCursorPos(x,y);
    }

SendMessage von der Windows API, wurde verwendet um Clicks zu emulieren

    void realmouse::doleftclick() {
        POINT pos_cursor;
        HWND hwnd_outra_win;
        GetCursorPos(&pos_cursor);
        hwnd_outra_win = WindowFromPoint(pos_cursor);
        SendMessage(hwnd_outra_win,WM_LBUTTONDOWN,MK_LBUTTON,MAKELPARAM(pos_cursor.x,pos_cursor.y));
        SendMessage(hwnd_outra_win,WM_LBUTTONUP,0,MAKELPARAM(pos_cursor.x,pos_cursor.y));
    }

SendInput von der Windows API, wurde verwendet um das Scrollrad zu emulieren

    void realmouse::doscrolldown() {
        INPUT in;
        in.type = INPUT_MOUSE;
        in.mi.dx = 0;
        in.mi.dy = 0;
        in.mi.dwFlags = MOUSEEVENTF_WHEEL;
        in.mi.time = 0;
        in.mi.dwExtraInfo = 0;
        in.mi.mouseData = (DWORD)-1;
        SendInput(1,&in,sizeof(in));
    }

### Ausblenden & rendern
Das ausblenden des globalen MAuszeigers unter Windows stellt sich als viel schwieriger da als erwartet. Laut API lässt sich der Cursor ganz einfach mit folgendem Befehl verstecken:

    ShowCursor(false)

Leider funktioniert dies nur im eigenen Fenster und wenn es den Fokus hat. Online wurde öfter empfohlen es zu Versuchen, indem zuerst dem aktuellen Fenster unter dem Curser die Capion gegeben wird. Aber auch dieser Code führe zu keinem Erfolg!

Das Verstecken des Cursors ist somit nicht ganz einfach zu implementieren. Es gäbe meiner Meinung nach 3 Mögliche Lösungsansätze für die Bachelorarbeit:

- Ein unsichtbares Fenster über den gesamten Bildschirm
    - Pro: Einfaches Mauscursor handling
    - Contra: Alle Events müssen richtig an die unterliegenden Fenster weitergegeben werden
- Denn Cursor im unteren rechten Bildschirmrand verstecken
    - Pro: Einfache zu implementieren zum Verstecken
    - Contra: Komplizierteres Handling wenn der Cursor in Aktion tretten muss
- Denn Cursor nicht verstecken, eine Maus kontrolliert immer den original Cursor
    - Pro: Einfacheres switchen bei Mausaktionen für den richtigen Cursor
    - Contra: Komplizierteres Handling wer jetzt wann den Maincursor erhält

## Linux & OSX
### Globale Mausevents
### Mausfunktion
### Ausblenden & rendern

[zurück](https://github.com/i3luefirech/mmP2bachr2/wiki)