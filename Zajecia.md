# <a name="z10"></a> Dziesiąte zajęcia - 24 maja 2017

## Projekty - terminy konsultacji

Ustalam cztery dodatkowe terminy konsultacji dotyczących projektów:

1. 25.05.2017 (czwartek), 12:15-13:45
1. 1.06.2017 (czwartek), 12:15-13:45 
1. 6.06.2017 (wtorek), 11:15-12:45
1. 9.06.2017 (piątek), 12:15-13:45

Konsultacje odbędą się na wydziale MIM UW w pokoju 5460.

## Egzamin

Termin egzaminu to 14 czerwca (środa), w godz. 18-21 (uwaga na zmianę).

Na [[odpowiedniej stronie|egzamin]] znajdą Państwo wymagania egzaminacyjne.

## Projekt - Dynablaster

```c++
//
// ZPK 2016
//

#include <allegro5/allegro.h>
#include <allegro5/allegro_primitives.h>
#include "allegro5/allegro_image.h"

#include <iostream>
using namespace std;

//
// Konfiguracja gry
//

const int sz = 13;	// szerokość planszy
const int wy = 13;	// wysokość planszy

const int k_sz = 35;	// szerokość (piksele) kafelka
const int k_wy = 35;	// wysokość (piksele) kafelka

const float FPS = 60;       // Frames Per Second

const int screen_w = sz*k_sz;   // szerokość ekranu (screen width)
const int screen_h = wy*k_wy;    // wysokość ekranu (screen height)

// Każdy z graczy dostaje jeden punkt energii co 1/FPS sekundy

const int energia_ruchu = 7;	// ruch można wykonać tylko gdy energia >= 7
const int dlugosc_lontu = 70;	// czas do wybuchu bomby
const int czas_wybuchu = 14;	// długość eksplozji

bool key[ALLEGRO_KEY_MAX];  // wciśnięte klawisze
 
bool wyjdz = false;
bool wybuchl[2];

/********************************************************************************
 * Tu rozpoczyna się istotna część kodu                                         *
 ********************************************************************************/
 
//
// Struktury danych
//

enum typ_kafelka
{ 
    pusty = 0,
    
    // kafelki - poziom podłogi
    
    zwykla_podloga,

    // kafelki - ściany
    
    niezniszczalna, zwykla,

    // kafelki - obiekty
    
    gracz, bomba, bonus_bomba, bonus_zasieg, 

    // kafelki - wybuchy
    
    wybuch,
    
    // potrzebne do deklaracji tablicy poniżej
    
    liczba_kafelkow
};

struct kafelek
{
    enum typ_kafelka typ;
    
    int wariant;
    
    // pole wykorzystywane przez bomby
    int kto; // wykorzystujemy to pole, by pamiętać, który gracz postawił bombę
    // pole wykorzystywane przez bomby i wybuch
    int dl; // ile pozostało jeszcze czasu do wybuchu / do wypalenia
};

const string plik_z_kafelkiem[liczba_kafelkow] =
{
    "kafelki/pusty.png", // pusty
    "kafelki/pavement.png", // zwykla_podloga
    "kafelki/sciana_niezniszczalna.png", // ściana niezniszczalna
    "kafelki/sciana.png", // ściana zwykla
    "kafelki/gracz.png", // gracz
    "kafelki/bomba.png", // bomba
    "kafelki/bonus_bomba.png", // bonus_bomba
    "kafelki/bonus_zasieg.png", // bonus_zasieg
    "kafelki/wybuch.png"  // wybuch
};

struct gracz
{
    int x, y; // pozycja na planszy
    
    int kolor; // 0 lub 1, wybiera wariant kafelka "gracz"
        
    int energia;
    
    int ile_bomb;
    int zasieg_wybuchu;
    
    bool moze_stawiac;
};

struct plansza
{
    struct kafelek podloga[sz][wy];
    struct kafelek sciana[sz][wy];
    struct kafelek obiekt[sz][wy];
    struct kafelek wybuch[sz][wy];

    struct gracz g[2];
};

//
// Zmienne
//

struct plansza p;

ALLEGRO_BITMAP* bitmapa[liczba_kafelkow];

//
// Inicjalizacja
//

bool przygotuj_bitmapy()
{
    for (int i = 0; i < liczba_kafelkow; i++) {
        bitmapa[i] = al_load_bitmap(plik_z_kafelkiem[i].c_str());
        
        if (!bitmapa[i]) {
            cerr << "Błąd podczas wczytywania bitmapy " << plik_z_kafelkiem[i] << "." << endl;
            return false;
        }
    }
    
    return true;
}

void przygotuj_plansze()
{
    //
    // jeszcze nikt nie wybuchł...
    //
    for (int i = 0; i < 2; i++) {
        wybuchl[i] = false;
    }
    
    // 
    // poziom podłogi
    //
    
    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            p.podloga[i][j].typ = zwykla_podloga;
            p.podloga[i][j].wariant = random() % 4; // mamy 4 warianty podłogi
        }
    }

    // 
    // czyścimy poziom planszy
    //

    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            p.sciana[i][j].typ = pusty;
            p.sciana[i][j].wariant = 0;
        }
    }

    //
    // rozrzucamy losowo rumowisko
    //
    
    for (int i = 0; i < sz*wy*3/4; i++) {
        p.sciana[random() % sz][random() % wy].typ = zwykla;
    }
    
    //
    // obok graczy musi być pusta przestrzeń
    //
    
    p.sciana[1][1].typ = pusty;
    p.sciana[2][1].typ = pusty;
    p.sciana[1][2].typ = pusty;

    p.sciana[sz-2][wy-2].typ = pusty;
    p.sciana[sz-3][wy-2].typ = pusty;
    p.sciana[sz-2][wy-3].typ = pusty;
    
    //
    // plansza otoczona jest niezniszczalnymi ścianami
    //
    
    for (int i = 0; i < sz; i++) {
        p.sciana[i][0].typ = niezniszczalna;
        p.sciana[i][0].wariant = 0;
        
        p.sciana[i][wy-1].typ = niezniszczalna;
        p.sciana[i][wy-1].wariant = 0;        
    }

    for (int i = 0; i < wy; i++) {
        p.sciana[0][i].typ = niezniszczalna;
        p.sciana[0][i].wariant = 0;
        
        p.sciana[sz-1][i].typ = niezniszczalna;
        p.sciana[sz-1][i].wariant = 0;        
    }

    // 
    // niezniszczalne kolumny
    //
    
    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            if ((i % 2 == 0) && (j % 2 == 0)) {
                p.sciana[i][j].typ = niezniszczalna;
                p.sciana[i][j].wariant = 0;
            }
        }
    }

    //
    // rozstawiamy bonusy
    //

    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            p.obiekt[i][j].typ = pusty;
            p.obiekt[i][j].wariant = 0;

            if (p.sciana[i][j].typ == zwykla) {
                switch (random() % 10) {
                case 0:
                    p.obiekt[i][j].typ = bonus_bomba;
                    p.obiekt[i][j].wariant = 0;
                    p.obiekt[i][j].dl = (czas_wybuchu*3)/2;
                    break;
                case 1:
                    p.obiekt[i][j].typ = bonus_zasieg;
                    p.obiekt[i][j].wariant = 0;
                    p.obiekt[i][j].dl = (czas_wybuchu*3)/2;
                    break;
                }
            }
        }
    }
        
    //
    // rozstawiamy graczy
    //
    
    p.g[0].x = sz - 2; p.g[0].y = wy - 2; // prawy dolny róg
    p.g[0].kolor = 0;
    p.g[0].energia = 100; // zaczynamy gotowi do działania :)
    p.g[0].ile_bomb = 1;
    p.g[0].zasieg_wybuchu = 1;
    p.g[0].moze_stawiac = true;
    
    p.g[1].x = 1; p.g[1].y = 1; // lewy górny róg
    p.g[1].kolor = 1;
    p.g[1].energia = 100;
    p.g[1].ile_bomb = 1;
    p.g[1].zasieg_wybuchu = 1;
    p.g[1].moze_stawiac = true;
}

//
// Rysowanie planszy
//

void rysuj_plansze()
{
    al_clear_to_color(al_map_rgb(0,0,0));
        
    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            // najpierw podłoga
            al_draw_bitmap_region(bitmapa[p.podloga[i][j].typ], p.podloga[i][j].wariant*k_sz, 
                                  0, k_sz, k_wy, i*k_sz, j*k_sz, 0);

            // potem obiekty
            al_draw_bitmap_region(bitmapa[p.obiekt[i][j].typ], p.obiekt[i][j].wariant*k_sz, 
                                  0, k_sz, k_wy, i*k_sz, j*k_sz, 0);
            
            // później ściany - mogą przykrywać obiekty
            al_draw_bitmap_region(bitmapa[p.sciana[i][j].typ], p.sciana[i][j].wariant*k_sz, 
                                  0, k_sz, k_wy, i*k_sz, j*k_sz, 0);
            
            // teraz gracze
            
            for (int k = 0; k < 2; k++) {
                if (p.g[k].x == i && p.g[k].y == j) {
                    // k-ty gracz stoi na polu (i,j)
                    
                    al_draw_bitmap_region(bitmapa[gracz], (p.g[k].kolor * 4) * k_sz,
                                          0, k_sz, k_wy, i*k_sz, j*k_sz, 0);
                }
            }
            
            // na końcu wybuchy
            al_draw_bitmap_region(bitmapa[p.wybuch[i][j].typ], p.wybuch[i][j].wariant*k_sz, 
                                  0, k_sz, k_wy, i*k_sz, j*k_sz, 0);
        }
    }
    
    //
    // wyświetlamy zasięg i ilość bomb każdego z graczy
    //
    
    for (int i = 0; i < 2; i++) {
        int x;
        
        if (i == 0) {
            x = sz - 1;
        } else {
            x = 0;
        }
        
        for (int j = 0; j < p.g[i].ile_bomb; j++) {
            al_draw_bitmap_region(bitmapa[bomba], 0, 
                                  0, k_sz, k_wy, x*k_sz, j*k_sz, 0);
        }

        for (int j = 0; j < p.g[i].zasieg_wybuchu; j++) {
            al_draw_bitmap_region(bitmapa[wybuch], 0, 
                                  0, k_sz, k_wy, x*k_sz, (wy-1-j)*k_sz, 0);
        }
    }
}

//
// Mechanika gry
//

void aktualizuj_plansze()
{
    //
    // 
    //
    
    for (int i = 0; i < 2; i++) {
        if (p.obiekt[p.g[i].x][p.g[i].y].typ == bonus_bomba) {
            p.g[i].ile_bomb++;
            p.obiekt[p.g[i].x][p.g[i].y].typ = pusty;
            p.obiekt[p.g[i].x][p.g[i].y].dl = 0;
        }
        if (p.obiekt[p.g[i].x][p.g[i].y].typ == bonus_zasieg) {
            p.g[i].zasieg_wybuchu++;
            p.obiekt[p.g[i].x][p.g[i].y].typ = pusty;
            p.obiekt[p.g[i].x][p.g[i].y].dl = 0;
        }
    }
    
    //
    // skanujemy planszę w poszukiwaniu wybuchów
    //
    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            if (p.wybuch[i][j].typ == wybuch) {
                p.wybuch[i][j].dl--;
                if (p.wybuch[i][j].dl % 3 == 0) {
                    p.wybuch[i][j].wariant = (p.wybuch[i][j].wariant + 1) % 2;
                }
                            
                if (p.obiekt[i][j].typ == bomba) {
                    // bomba wybucha od razu
                    
                    p.obiekt[i][j].dl = 0;
                }
                
                if (p.wybuch[i][j].dl == 0) {
                    p.wybuch[i][j].typ = pusty;
                } else {
                    if (p.g[0].x == i && p.g[0].y == j) {
                        wyjdz = true;
                        wybuchl[0] = true;
                    }
                    if (p.g[1].x == i && p.g[1].y == j) {
                        wyjdz = true;
                        wybuchl[1] = true;
                    }
                    
                    if (p.obiekt[i][j].typ == bonus_bomba ||
                        p.obiekt[i][j].typ == bonus_zasieg) {
                        p.obiekt[i][j].dl--;
                        
                        if (p.obiekt[i][j].dl <= 0) {
                            p.obiekt[i][j].typ = pusty;
                            p.obiekt[i][j].dl = 0;
                        }
                    }
                    
                }
            }
        }
    }

    //
    // skanujemy planszę w poszukiwaniu bomb
    //
    
    for (int i = 0; i < sz; i++) {
        for (int j = 0; j < wy; j++) {
            if (p.obiekt[i][j].typ == bomba) {
                //  na polu (i,j) stoi bomba
                
                p.obiekt[i][j].dl--;
                
                if (p.obiekt[i][j].dl <= 0) {
                    // bomba wybuchła
                    
                    // czyja to bomba?
                    int kto = p.obiekt[i][j].kto;

                    // usuwamy ją z planszy
                    p.obiekt[i][j].typ = pusty;
                    p.obiekt[i][j].wariant = 0;
                    
                    // gracz może ją znów stawiać
                    p.g[kto].ile_bomb++;
                    
                    int z = p.g[kto].zasieg_wybuchu;
                    int k;
                                    
                    // propagacja wybuchu w górę
                    k = 0;
                    while (k <= z) {
                        if (p.sciana[i][j-k].typ == pusty) {
                            // puste pole
                            p.wybuch[i][j-k].typ = wybuch;
                            p.wybuch[i][j-k].dl = czas_wybuchu;
                        } else if (p.sciana[i][j-k].typ == zwykla) {
                            // sciana zwykła
                            p.wybuch[i][j-k].typ = wybuch;
                            p.wybuch[i][j-k].dl = czas_wybuchu;
                            
                            // jest niszczona przez wybuch
                            p.sciana[i][j-k].typ = pusty;
                            
                            break;
                        } else {
                            // sciana niezniszczalna
                            break;
                        }
                        k++;
                    }


                    // propagacja wybuchu w dół
                    k = 0;
                    while (k <= z) {
                        if (p.sciana[i][j+k].typ == pusty) {
                            // puste pole
                            p.wybuch[i][j+k].typ = wybuch;
                            p.wybuch[i][j+k].dl = czas_wybuchu;
                        } else if (p.sciana[i][j+k].typ == zwykla) {
                            // sciana zwykła
                            p.wybuch[i][j+k].typ = wybuch;
                            p.wybuch[i][j+k].dl = czas_wybuchu;
                            
                            // jest niszczona przez wybuch
                            p.sciana[i][j+k].typ = pusty;
                            
                            break;
                        } else {
                            // sciana niezniszczalna
                            break;
                        }
                        k++;
                    }


                    // propagacja wybuchu w lewo
                    k = 0;
                    while (k <= z) {
                        if (p.sciana[i-k][j].typ == pusty) {
                            // puste pole
                            p.wybuch[i-k][j].typ = wybuch;
                            p.wybuch[i-k][j].dl = czas_wybuchu;
                        } else if (p.sciana[i-k][j].typ == zwykla) {
                            // sciana zwykła
                            p.wybuch[i-k][j].typ = wybuch;
                            p.wybuch[i-k][j].dl = czas_wybuchu;
                            
                            // jest niszczona przez wybuch
                            p.sciana[i-k][j].typ = pusty;
                            
                            break;
                        } else {
                            // sciana niezniszczalna
                            break;
                        }
                        k++;
                    }

                    // propagacja wybuchu w prawo
                    k = 0;
                    while (k <= z) {
                        if (p.sciana[i+k][j].typ == pusty) {
                            // puste pole
                            p.wybuch[i+k][j].typ = wybuch;
                            p.wybuch[i+k][j].dl = czas_wybuchu;
                        } else if (p.sciana[i+k][j].typ == zwykla) {
                            // sciana zwykła
                            p.wybuch[i+k][j].typ = wybuch;
                            p.wybuch[i+k][j].dl = czas_wybuchu;
                            
                            // jest niszczona przez wybuch
                            p.sciana[i+k][j].typ = pusty;
                            
                            break;
                        } else {
                            // sciana niezniszczalna
                            break;
                        }
                        k++;
                    }
                    
                }
            }
        }
    }
    
}

//
// Reakcja na akcje graczy
//

void ruchy_graczy()
{
    // gracz 0: strzałki
    
    int x = p.g[0].x;
    int y = p.g[0].y;
    int energia = p.g[0].energia;
    int ile_bomb = p.g[0].ile_bomb;
    bool moze_stawiac = p.g[0].moze_stawiac;
    
    if (key[ALLEGRO_KEY_LEFT] && energia > energia_ruchu) {
        if (p.sciana[x-1][y].typ == pusty && p.obiekt[x-1][y].typ != bomba) {
            energia = 0; x = x-1;
        }
    }
    if (key[ALLEGRO_KEY_RIGHT] && energia > energia_ruchu) {
        if (p.sciana[x+1][y].typ == pusty && p.obiekt[x+1][y].typ != bomba) {
            energia = 0; x = x+1;
        }
    }
    if (key[ALLEGRO_KEY_DOWN] && energia > energia_ruchu) {
        if (p.sciana[x][y+1].typ == pusty && p.obiekt[x][y+1].typ != bomba) {
            energia = 0; y = y+1;
        }
    }
    if (key[ALLEGRO_KEY_UP] && energia > energia_ruchu) {
        if (p.sciana[x][y-1].typ == pusty && p.obiekt[x][y-1].typ != bomba) {
            energia = 0; y = y-1;
        }
    }
    if (key[ALLEGRO_KEY_FULLSTOP] && p.obiekt[x][y].typ == pusty) {
        if (ile_bomb > 0 && moze_stawiac) {
            ile_bomb--;
            p.obiekt[x][y].typ = bomba;
            p.obiekt[x][y].kto = 0;
            p.obiekt[x][y].dl = dlugosc_lontu;
            moze_stawiac = false;
        }
    }
    
    p.g[0].x = x;
    p.g[0].y = y;
    p.g[0].energia = energia;
    p.g[0].ile_bomb = ile_bomb;
    p.g[0].moze_stawiac = moze_stawiac;
    
    // gracz 1: WASD
    
    x = p.g[1].x;
    y = p.g[1].y;
    energia = p.g[1].energia;
    ile_bomb = p.g[1].ile_bomb;
    moze_stawiac = p.g[1].moze_stawiac;
    
    if (key[ALLEGRO_KEY_A] && energia > energia_ruchu) {
        if (p.sciana[x-1][y].typ == pusty && p.obiekt[x-1][y].typ != bomba) {
            energia = 0; x = x-1;
        }
    }
    if (key[ALLEGRO_KEY_D] && energia > energia_ruchu) {
        if (p.sciana[x+1][y].typ == pusty && p.obiekt[x+1][y].typ != bomba) {
            energia = 0; x = x+1;
        }
    }
    if (key[ALLEGRO_KEY_S] && energia > energia_ruchu) {
        if (p.sciana[x][y+1].typ == pusty && p.obiekt[x][y+1].typ != bomba) {
            energia = 0; y = y+1;
        }
    }
    if (key[ALLEGRO_KEY_W] && energia > energia_ruchu) {
        if (p.sciana[x][y-1].typ == pusty && p.obiekt[x][y-1].typ != bomba) {
            energia = 0; y = y-1;
        }
    }
    if (key[ALLEGRO_KEY_TAB] && p.obiekt[x][y].typ == pusty) {
        if (ile_bomb > 0 && moze_stawiac) {
            ile_bomb--;
            p.obiekt[x][y].typ = bomba;
            p.obiekt[x][y].kto = 1;
            p.obiekt[x][y].dl = dlugosc_lontu;
            moze_stawiac = false;
        }
    }

    p.g[1].x = x;
    p.g[1].y = y;
    p.g[1].energia = energia;
    p.g[1].ile_bomb = ile_bomb;
    p.g[1].moze_stawiac = moze_stawiac;

}

/**************************************************************************
 * To kończy się istotna część kodu. Kod poniżej jest w miarę generyczny  *
 **************************************************************************/
 
ALLEGRO_DISPLAY *display = NULL;
ALLEGRO_EVENT_QUEUE *event_queue = NULL;
ALLEGRO_TIMER *timer = NULL;

int init()
{
    srandom( time(NULL) );
    
    if(!al_init()) {
        cerr << "Błąd podczas inicjalizacji allegro." << endl;
        return -1;
    }
  
    if (!al_init_primitives_addon()) {
        cerr << "Błąd podczas inicjalizacji dodatku 'primitives'." << endl;
        return -1;
    }
    
    if(!al_init_image_addon()) {
        cerr << "Błąd podczas inicjalizacji dodatku 'image'." << endl;
        return -1;
    }

    if(!al_install_keyboard()) {
        cerr << "Błąd podczas inicjalizacji klawiatury." << endl;
        return -1;
    }
  
    timer = al_create_timer(1.0 / FPS);
    if(!timer) {
        cerr << "Błąd podczas inicjalizacji zegara." << endl;
        return -1;
    }
 
    display = al_create_display(screen_w, screen_h);
    if(!display) {
        cerr << "Błąd podczas inicjalizacji ekranu." << endl;
        al_destroy_timer(timer);
        return -1;
    }

    event_queue = al_create_event_queue();
    if(!event_queue) {
        cerr << "Błąd podczas inicjalizacji kolejki zdarzeń." << endl;
        al_destroy_display(display);
        al_destroy_timer(timer);
        return -1;
    }
  
    al_register_event_source(event_queue, al_get_display_event_source(display));  
    al_register_event_source(event_queue, al_get_timer_event_source(timer));  
    al_register_event_source(event_queue, al_get_keyboard_event_source());
    al_clear_to_color(al_map_rgb(0,0,0));
  
    al_flip_display();  
    al_start_timer(timer);

    return 0;
}

int main(int argc, char ** argv)
{
    if (init() != 0) {
        cerr << "Inicjalizacja nie powiodła się." << endl;
        return -1;
    }

    if (!przygotuj_bitmapy()) {
        return -1;
    }
    
    przygotuj_plansze();
    
    //
    // Event loop - główna pętla programu
    //

    bool przerysuj = true;
        
    while(!wyjdz)
    {
        ALLEGRO_EVENT ev;
        al_wait_for_event(event_queue, &ev);

        if(ev.type == ALLEGRO_EVENT_TIMER) {
            //
            // minęła 1/60 (1/FPS) część sekundy
            //
            p.g[0].energia++;
            p.g[1].energia++;
            przerysuj = true;

            ruchy_graczy();

            aktualizuj_plansze();

        } else if (ev.type == ALLEGRO_EVENT_KEY_DOWN) {
            key[ev.keyboard.keycode] = true;
        } else if (ev.type == ALLEGRO_EVENT_KEY_UP) {
            key[ev.keyboard.keycode] = false;
            
            if (ev.keyboard.keycode == ALLEGRO_KEY_ESCAPE) {
                wyjdz = true;
            }
            
            if (ev.keyboard.keycode == ALLEGRO_KEY_FULLSTOP) {
                p.g[0].moze_stawiac = true;
            }
            if (ev.keyboard.keycode == ALLEGRO_KEY_TAB) {
                p.g[1].moze_stawiac = true;
            }
        }

        if(przerysuj && al_is_event_queue_empty(event_queue)) {
            przerysuj = false;

            rysuj_plansze();

            al_flip_display();
         }    
    }

    if (wybuchl[0]) {
        cout << "wybuchl gracz nr 0" << endl;
    }
    if (wybuchl[1]) {
        cout << "wybuchl gracz nr 1" << endl;
    }

    while(true)
    {
        ALLEGRO_EVENT ev;
        al_wait_for_event(event_queue, &ev);

        if (ev.type == ALLEGRO_EVENT_KEY_UP) {
            if (ev.keyboard.keycode == ALLEGRO_KEY_ESCAPE) {
                break;
            }
        }
    }
    
    return 0;
}
```

## Projekt - Piano Tiles

```c++
//
// ZPK 2016
//

#include <MidiFile.h>
#include <Options.h>
#include <vector>
#include <iostream>
#include <iomanip>
#include <fluidsynth.h>
#include <allegro5/allegro.h>
#include <allegro5/allegro_primitives.h>

const float TPS = 1000;   // ticks per second - clock resolution
const float QPS = 1;      // quarter notes per second
const float FPS = 60;     // display frames per second

const string compositions[] = {
    "scott-joplin-peacherine-rag.mid",
    "frederic-chopin-nocturne-no20.mid",
    "40-1-polonaise.mid",
    "frederic-chopin-piano-sonata-2-op35-3-funeral-march.mid"
};

string composition_filename = compositions[3];

using namespace std;

class Note
{
    int start, end;
    int tone;
    int velocity;
    int key;
    ALLEGRO_COLOR color;
    
public:
    Note() {
        start = end = tone = velocity = key = -1;
        color = al_map_rgb(255,255,255);
    }
    Note(int s, int e, int t, int v, int k)
        : start(s), end(e), tone(t), velocity(v), key(k)
    {
        color = al_map_rgb(255,255,255);
    }
    
    void setStart(int s) { start = s; }
    void setEnd(int e) { end = e; }
    void setTone(int t) { tone = t; }
    void setVelocity(int v) { velocity = v; }
    void setKey(int k) { key = k; }
    void setColor(ALLEGRO_COLOR c) { color = c; }
    
    int getStart() const { return start; }
    int getEnd() const { return end; }
    int getTone() const { return tone; }
    int getVelocity() const { return velocity; }
    int getKey() const { return key; }    
    ALLEGRO_COLOR getColor() const { return color; }
};

ostream& operator<<(ostream& os, const Note& n)
{
    return os << n.getStart() << " -- " << n.getEnd() << ": " << n.getTone() << " " << n.getVelocity() << " " << n.getKey();
}

bool operator<=(const Note& n, int t) 
{
    return n.getStart() <= t;
}

bool operator<=(int t, const Note& n)
{
    return t <= n.getEnd();
}

class Composition
{
    vector<Note> n;
    
    int lowRange, highRange;
    int tpq;
    
public:
    int getTPQ() { return tpq; }
    
    bool load(string filename) {
        MidiFile midifile;
        midifile.read(filename);
        midifile.joinTracks();
    
        tpq = midifile.getTicksPerQuarterNote();
        
        lowRange = 255; highRange = 0;
        
        int e = 0;
        int tick = 0;
    
        int start[256];
        int v[256];
    
        // Czytanie nut z pliku MIDI
        while (e < midifile[0].size()) {
        
            while (e < midifile[0].size() && midifile[0][e].tick <= tick) {
                cout << "Tick: " << tick << ". ";
                cout << "Event: " << e << ". ";
                
                if ((midifile[0][e][0] & 0xF0) == 0x90 && midifile[0][e][2] > 0) {
                    cout << " Note ON (track " << midifile[0][e].track << ") " << (int) midifile[0][e][1] << ".";

                    int note = midifile[0][e][1];
                    
                    if (note < lowRange) { lowRange = note; }
                    if (note > highRange) { highRange = note; }
                    
                    start[note] = tick;
                    v[note] = midifile[0][e][2];
                
                } else if ((midifile[0][e][0] & 0xF0) == 0x80 
                          || ((midifile[0][e][0] & 0xF0) == 0x90 && midifile[0][e][2] == 0)) {
                    cout << " Note OFF " << (int) midifile[0][e][1] << ".";
            
                    Note note(start[midifile[0][e][1]], tick, midifile[0][e][1], v[midifile[0][e][1]], -1);
                    note.setKey(0);
                    
                    n.push_back(note);
                } else {
                    cout << " Event type " << hex << (int) midifile[0][e][0] << " " << (int) midifile[0][e][1] << " " << (int) midifile[0][e][2] << dec;
                }
                cout << endl;
                e++;
            }
        
            tick++;
        }
        
        int lasttick[4] = { 0, 0, 0, 0 };
        
        // randomly assign note keys
        for (Note& note: n) {            
            for (int i = 0; i < 4; i++) {
                if (note.getStart() > lasttick[i] + 50 && note.getEnd() - note.getStart() > 30) {
                    if (rand() % 100 <= 25) {
                        lasttick[i] = note.getEnd() + (note.getEnd() - note.getStart());
                        note.setKey(i+1);
                    }
                }
            }
        }
        
        return n.size() > 0;
    }
    
    int getLowRange() {
        return lowRange;
    }
    
    int getHighRange() {
        return highRange;
    }

    vector<Note>& getNotes() {
        return n;
    }
};

class Piano
{
    fluid_settings_t* settings;
    fluid_synth_t* synth;
    fluid_player_t* player;
    fluid_audio_driver_t* adriver;

    string soundfont, driver;
    
public:
    Piano(string _soundfont = "fluidr3.sf2", string _driver = "portaudio")
        : soundfont(_soundfont), driver(_driver)
    {
        settings = NULL;
        synth = NULL;
        player = NULL;
        adriver = NULL;
    }

    ~Piano() {
        if (adriver) { delete_fluid_audio_driver(adriver); }
        if (player) { delete_fluid_player(player); }
        if (synth) { delete_fluid_synth(synth); }
        if (settings) { delete_fluid_settings(settings); }
    }
        
    bool init() {
        settings = new_fluid_settings();
        synth = new_fluid_synth(settings);
        player = new_fluid_player(synth);
        fluid_settings_setstr(settings, "audio.driver", driver.c_str());
        adriver = new_fluid_audio_driver(settings, synth);

        if (fluid_synth_sfload(synth, soundfont.c_str(), 1) == FLUID_FAILED) {
            return false;
        }
        
        return true;
    }
    
    void play(const Note& n) {
        fluid_synth_noteon(synth, 0, n.getTone(), n.getVelocity());
    }
    
    void stop(const Note& n) {
        fluid_synth_noteoff(synth, 0, n.getTone());                
    }
};

class Display
{
    ALLEGRO_DISPLAY     *display = NULL;
    ALLEGRO_EVENT_QUEUE *event_queue = NULL;
    ALLEGRO_TIMER       *timer = NULL;
    
    int width, height;
    int lowRange, highRange;
    
public:
    Display()
    {
        lowRange = 0;
        highRange = 255;
    }
    
    ~Display()
    {
        if (display) { al_destroy_display(display); }
    }
    
    bool init(int w = 1024, int h = 600) {
        width = w;
        height = h;
        
        if (!al_init() || !al_init_primitives_addon() || !al_install_keyboard()) {
             return false;
        }
        display = al_create_display(width, height);

        event_queue = al_create_event_queue();

        if (!event_queue) { return false; }
    
        timer = al_create_timer(1.0/TPS);

        if (!timer) { return false; }
    
        al_register_event_source(event_queue, al_get_display_event_source(display));
        al_register_event_source(event_queue, al_get_timer_event_source(timer)); 
        al_register_event_source(event_queue, al_get_keyboard_event_source());
        al_start_timer(timer);
        
        clear(); flip();
        
        return true;
    }

    void setRange(int l, int h) { lowRange = l; highRange = h; }
    
    void drawNote(const Note& n, int tick)
    {
        float noteWidth = (float) width / (float) (highRange - lowRange + 1);
        
        float relTone = n.getTone() - lowRange;
        al_draw_filled_rectangle(0.05 * noteWidth + relTone * noteWidth, n.getStart() - tick, (relTone + 0.95) * noteWidth, n.getEnd() - tick, n.getColor());
    }
    
    void waitForEvent(ALLEGRO_EVENT &ev) {
        al_wait_for_event(event_queue, &ev);
    }
    
    bool eventQueueEmpty() {
        return al_is_event_queue_empty(event_queue);
    }
    
    void clear() {
        al_clear_to_color(al_map_rgb(0,0,0));
    }
    
    void flip() {
        al_flip_display();
    }
    
    int getWidth() { return width; }
    int getHeight() { return height; }
};

class Game
{
    int state;

protected:
    Composition c;
    int tick;
    
    virtual void evaluateGameState() {}
    
public:
    static const int PreGame = 1;
    static const int InProgress = 2;
    static const int GameWon = 3;
    static const int GameLost = 4;
    
    Game() {
        setGameState(PreGame);
        tick = 0;
    }

    void init(Composition _c) {
        c = _c;
        setGameState(InProgress);
        tick = 0;
    }

    int getGameState() { return state; }
    void setGameState(int s) { state = s; }
    
    void nextBeat() { 
        tick++; this -> evaluateGameState();
    }
    void setBeat(int t) { tick = t; }
    int getBeat() { return tick; }
            
    virtual void keyDown(int) {}
    virtual void mouseClick(int, int) {}

    virtual void draw(Display&) {}
    
    virtual void play(Piano& p) {
        bool play = false;
        for (Note n: c.getNotes()) {
            if (n.getStart() >= tick || n.getEnd() >= tick) {
                play = true;
            }
            if (n.getStart() == tick) {
                cout << n << endl;
                p.play(n);
            }
            if (n.getEnd() == tick) {
                p.stop(n);
            }
        }
        if (!play) {
            state = GameWon;
        }
    }
};

class MusicalBox : public Game
{    
public:
    virtual void draw(Display &d) {
        d.setRange(c.getLowRange(), c.getHighRange());
        
        for (Note n: c.getNotes()) {
            if (n.getStart() <= tick) {
                n.setColor(al_map_rgb(0,0,255));
            } else {
                n.setColor(al_map_rgb(255,255,255));
            }
            d.drawNote(n, tick);
        }
    }
};

class PianoTiles : public Game
{
    void evaluateGameState() {
        // check if there are unplayed notes that moved out of the time frame
        for (Note& n: c.getNotes()) {
            if (n.getEnd() <= tick - 20 && n.getKey() > 0) {
                n.setKey(-n.getKey()); n.setColor(al_map_rgb(100, 0, 0)); break;
            }
        }
    }

public:
    virtual void draw(Display &d) {
        d.setRange(1, 4);
        
        al_draw_line(0,d.getHeight()/2,d.getWidth(),d.getHeight()/2, al_map_rgb(50,50,50),1);
        
        for (Note n: c.getNotes()) {
            if (n.getKey() >= 1 && n.getKey() <= 4) {
                // not played note
                Note p = n;
                p.setTone(p.getKey());
                d.drawNote(p, tick - 300);
            }
            if (n.getKey() >= -4 && n.getKey() <= -1) {
                // a played note
                Note p = n;
                p.setTone(-p.getKey());

                d.drawNote(p, tick - 300);
            }
        }
    }

    virtual void keyDown(int k) 
    {
        // find displayed notes with specified key and set their key to negative value
        // if no such note exists, player lost
        
        bool foundNote = false;
        
        for (Note& n: c.getNotes()) {
            if (n.getStart() <= tick + 20 && n.getEnd() >= tick - 20 && n.getKey() == k) {
                n.setKey(-k); n.setColor(al_map_rgb(0,0,100));
                foundNote = true; break;
            } else if (n.getStart() <= tick + 300 && n.getEnd() >= tick - 300 && n.getKey() == k) {
                n.setKey(-k); n.setColor(al_map_rgb(100, 0, 0)); break;
            }
        }        
        
        if (!foundNote) {
            // setGameState(GameLost);
            cout << "LOST" << endl;
        }
    }

};

int main(int argc, char** argv) 
{    
    srand(time(NULL));
    
    Piano p;   
 
    if (!p.init()) {
        cout << "Piano initialization failed." << endl; return -1;
    }

    Display d;
    
    int w = argc == 1 ? 400 : 1024;
    
    if (!d.init(w)) {
        cout << "Display initialization failed." << endl; return -1;
    }
    
    Composition c;
    
    if (!c.load(composition_filename)) {
        cout << "Failed to load midi file." << endl; return -1;
    }
       
    Game* g;
    
    if (argc > 1 && string(argv[1]) == "-b") {
        g = new MusicalBox();
    } else {
        g = new PianoTiles();
    }
    
    g -> init(c);
    g -> setBeat(-100);
    
    float nextFrameTime = 0.0;
    float nextBeatTime = 0.0;
    float time = 0.0;

    bool newFrame = true;
    bool newBeat = true;
    
    while (g -> getGameState() == Game::InProgress) {
        ALLEGRO_EVENT ev;
        d.waitForEvent(ev);
        
        if(ev.type == ALLEGRO_EVENT_TIMER) {
            time += 1.0 / TPS;
            
            if (time >= nextFrameTime) {
                nextFrameTime += 1.0 / FPS;
                newFrame = true;
            }
            if (time >= nextBeatTime) {
                nextBeatTime += 1.0 / (QPS * c.getTPQ());
                newBeat = true;
                
                g -> nextBeat();
            }
        }
        
        if (ev.type == ALLEGRO_EVENT_DISPLAY_CLOSE) {
            break;
        }
        
        if (ev.type == ALLEGRO_EVENT_KEY_DOWN) {
            if (ev.keyboard.keycode == ALLEGRO_KEY_ESCAPE) {
                break;
            }
            
            switch (ev.keyboard.keycode) {
            case ALLEGRO_KEY_A: g -> keyDown(1); break;
            case ALLEGRO_KEY_S: g -> keyDown(2); break;
            case ALLEGRO_KEY_D: g -> keyDown(3); break;
            case ALLEGRO_KEY_F: g -> keyDown(4); break;
            }
        }
        
        if (newBeat && d.eventQueueEmpty()) {
            newBeat = false;
            
            g -> play(p);
        }
        
        if (newFrame && d.eventQueueEmpty()) {
            newFrame = false;

            d.clear();            
            g -> draw(d);
            d.flip();
        }
    }
    

    return 0;
}
```

# <a name="z9"></a> Dziewiąte zajęcia - 10 maja 2017

* Omówienie tematów projektów
* Zadanie [Iteracje - smok Heighwaya](http://www.cke.edu.pl/images/_EGZAMIN_MATURALNY_OD_2015/Arkusze_egzaminacyjne/2009/informatyka/PR_2.pdf).
  Dla ciekawych polecam: [artykuł z Delty](http://www.deltami.edu.pl/temat/matematyka/zastosowania/2011/06/26/Uklady_iterowanych_przeksztalcen/), [fractal art](https://www.google.com/search?site=&tbm=isch&source=hp&biw=1280&bih=625&q=fractal+art&oq=fractal+art&gs_l=img.3..0j0i30l9.620.1728.0.1808.11.10.0.1.1.0.85.619.10.10.0....0...1ac.1.64.img..0.11.621.o8TV-D3in_c), [Mandelbulb](https://youtu.be/xO5fXGqeM5c).

# <a name="z8"></a> Ósme zajęcia - 26 kwietnia 2017

#### Biblioteka Allegro - podstawy

* [Instalacja](https://raw.githubusercontent.com/anagorko/zpk2014/master/z7/allegro_codeblocks.pdf)

* [Przykłady](https://github.com/anagorko/zpk2016/tree/master/allegro)

* Analiza programu. Uzupełnienie: [allegro primitives](https://www.allegro.cc/manual/5/primitives.html)

```c++
#include<iostream>
using namespace std;

#include <allegro5/allegro.h>
#include <allegro5/allegro_primitives.h>
#include <math.h>

const int w = 800;
const int h = 600;

const double a = -3.14;
const double b = 3.14;

double sup, inf, v[w];

double f(double x)
{
    return sin(x);
}

int zero_x()
{
    return w * (0 - a) / (b - a);
}

int zero_y()
{
    return h * (0 - inf) / (sup - inf);
}


void calculate()
{
    sup = -1000000;
    inf = 1000000;
    
    for (int i = 0; i < w; i++) {
        v[i] = f( a + ((b - a) * i) / w );
        
        if (v[i] > sup) { sup = v[i]; }
        if (v[i] < inf) { inf = v[i]; }
    }
    
    cout << "sup = " << sup << endl;
    cout << "inf = " << inf << endl;
}

int main(int argc, char** argv)
{
    ALLEGRO_DISPLAY       *display = NULL;
 
    al_init();
    al_init_primitives_addon();

    al_set_new_display_option(ALLEGRO_SAMPLE_BUFFERS, 1, ALLEGRO_SUGGEST);
    al_set_new_display_option(ALLEGRO_SAMPLES, 8, ALLEGRO_SUGGEST);
 
    display = al_create_display(w, h);

    calculate();
    
    al_clear_to_color(al_map_rgb(0,0,0));     
    al_draw_line(0, zero_y(), w, zero_y(), al_map_rgb(255,255,255), 2);
    al_draw_line(zero_x(),0, zero_x(), h, al_map_rgb(255,255,255), 2);

    for (int i = 0; i < w; i++) {
        al_draw_pixel(i, h - (v[i] / (sup - inf) * h + zero_y()), al_map_rgb(255,255,255));
    }
    
    al_flip_display();
    
    al_rest(3);
    al_destroy_display(display);    

    return 0;
}
```

## Simple Address Book - przykładowe rozwiązanie

```c++
#include<string>
#include<iostream>
#include<fstream>
#include<vector>
#include<algorithm>
using namespace std;

class Person
{
	string name, surname, phone, email;
	int id;

public:
	Person() {}

	void setName(string _name) { name = _name; }
	void setSurname(string _surname) { surname = _surname; }
	void setPhone(string _phone) { phone = _phone; }
	void setEmail(string _email) { email = _email; }
	void setId(int _id) { id = _id; }

	string getName() const { return name; }
	string getSurname() const { return surname; }
	string getPhone() const { return phone; }
	string getEmail() const { return email; }
	int getId() const { return id; }

	bool operator<(const Person& p) const {
		return name < p.name;
	}

	friend ostream& operator<<(ostream&, const Person&);
	friend istream& operator>>(istream&, Person&);
};

ostream& operator<<(ostream& os, const Person& p)
{
	return os << p.id << endl << p.name << endl << p.surname << endl << p.phone << endl << p.email << endl;
}

istream& operator>>(istream& is, Person& p)
{
	is >> p.id;
	string tmp; getline(is, tmp);

	getline(is, p.name);
	getline(is, p.surname);
	getline(is, p.phone);
	getline(is, p.email);

	return is;
}

class Addressbook
{
	vector<Person> p;

	int getFreeId()
	{
		int max_id = 0;
		for (auto &r: p) {
			if (r.getId() > max_id) { max_id = r.getId(); }
		}
		return max_id+1;
	}

public:
	Addressbook() {}

	void read(string filename) {
		Person r;

		fstream f;
		f.open(filename, ios::in);

		while (f>>r) {
			p.push_back(r);
		}
		f.close();
	}

	void write(string filename) {
		fstream f;

		f.open(filename, ios::out | ios::trunc);

		for (auto& r: p) {
			f << r;
		}
		f.close();
	}

	void add(Person &r) {
		r.setId(getFreeId());
		p.push_back(r);
	}

	void remove(int id) {
		for (auto i = p.begin(); i < p.end(); i++) {
			if (i -> getId() == id) {
				p.erase(i); return;
			}
		}
	}

	Person& get(int id) {
		for (auto &r: p) {
			if (r.getId() == id) return r;
		}
		Person r;
		r.setId(id);
		p.push_back(r);
		return p.back();
	}

	vector<Person>& getAll() { return p; }
};

string rekord(int liczba)
{
	if (liczba == 0 || liczba >= 5) {
		return "rekordów";
	} else if (liczba == 1) {
		return "rekord";
	} else {
		return "rekordy";
	}
}

void askForData(Person &p)
{
	string tmp;
	getline(cin,tmp);

	cout << "Podaj imie: ";
	if (p.getName() != "") { cout << "[" << p.getName() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setName(tmp); }

	cout << "Podaj nazwisko: ";
	if (p.getSurname() != "") { cout << "[" << p.getSurname() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setSurname(tmp); }

	cout << "Podaj telefon: ";
	if (p.getPhone() != "") { cout << "[" << p.getPhone() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setPhone(tmp); }

	cout << "Podaj email: ";
	if (p.getEmail() != "") { cout << "[" << p.getEmail() << "] "; }
	getline(cin,tmp); if (tmp != "") { p.setEmail(tmp); }
}

int main(int argc, char* argv[])
{
	string filename;

	cout << "Podaj nazwę książki adresowej: ";
	cin >> filename;

	Addressbook a;
	a.read(filename);

	cout << endl << "Odczytałem " << a.getAll().size() << " " << rekord(a.getAll().size()) << "." << endl;


	while(true) {
		string cmd;

		cout << "? "; cin >> cmd;

		if (cmd == "list") {
			string tmp; getline(cin, tmp);

			vector<Person>& p = a.getAll();
			for (const auto &r: p) {
				cout << r.getId() << ": " << r.getName() << " " << r.getSurname() << " "
				     << r.getPhone() << " " << r.getEmail() << endl;
			}

		} else if (cmd == "add") {
			Person r;
			askForData(r);
			a.add(r);
		} else if (cmd == "modify") {
			int id;
			cin >> id;
			Person &r = a.get(id);
			askForData(r);
		} else if (cmd == "remove") {
			int id;
			cin >> id;
			a.remove(id);
		} else if (cmd == "quit") {
			break;
		} else if (cmd == "sort") {
			string tmp; getline(cin,tmp);
			if (tmp == "" || tmp == " name") {
				sort(a.getAll().begin(), a.getAll().end());
			} else if (tmp == " surname") {
				sort(a.getAll().begin(), a.getAll().end(),
					[](const Person &l, const Person &r) { return l.getSurname() <  r.getSurname(); });
			} else if (tmp == " phone") {
				sort(a.getAll().begin(), a.getAll().end(),
					[](const Person &l, const Person &r) { return l.getPhone() <  r.getPhone(); });
			} else if (tmp == " email") {
				sort(a.getAll().begin(), a.getAll().end(),
					[](const Person &l, const Person &r) { return l.getEmail() <  r.getEmail(); });
			} else {
				cout << "Nieznany parametr: " << tmp << " (dopuszczalne: name, surname, phone, email)"<< endl;
			}
		} else {
			cout << "Podaj instrukcję: list, add, modify, remove, sort, quit" << endl;
		}

	}

	a.write(filename);

	cout << "Zapisałem " << a.getAll().size() << " " << rekord(a.getAll().size()) << "." << endl;

	return 0;
}
```

# <a name="z7"></a> Siódme zajęcia - 19 kwietnia 2017

## Algorytmy sortujące

* Sortowanie bąbelkowe: czas kwadratowy
* Sortowanie szybkie: oczekiwany czas liniowo-logarytmiczny
* Sortowanie przez scalanie: czas liniowo-logarytmiczny

## Projekt "Simple Address Book" - ciąg dalszy

### Klasa `Person`

```c++
class Person
{
	string name, surname, phone, email;
	int id;

public:
	Person() {}

	void setName(string _name) { name = _name; }
	void setSurname(string _surname) { surname = _surname; }
	void setPhone(string _phone) { phone = _phone; }
	void setEmail(string _email) { email = _email; }
	void setId(int _id) { id = _id; }

	string getName() const { return name; }
	string getSurname() const { return surname; }
	string getPhone() const { return phone; }
	string getEmail() const { return email; }
	int getId() const { return id; }

	bool operator<(Person& p) {
		return name < p.name;
	}

	friend ostream& operator<<(ostream&, const Person&);
	friend istream& operator>>(istream&, Person&);
};

ostream& operator<<(ostream& os, const Person& p) 
{
	return os << p.id << endl << p.name << endl << p.surname << endl << p.phone << endl << p.email << endl;
}

istream& operator>>(istream& is, Person& p) 
{
	is >> p.id;
	string tmp; getline(is, tmp);

	getline(is, p.name);
	getline(is, p.surname);
	getline(is, p.phone);
	getline(is, p.email);

	return is;
}
```

### Przykładowa sesja z programem

```
Podaj nazwę książki adresowej: test

Odczytałem 0 rekordów.
? add
Podaj imie: Andrzej
Podaj nazwisko: Nagórko
Podaj telefon: 
Podaj email: 
? add
Podaj imie: Monika
Podaj nazwisko: Nagórko
Podaj telefon: 
Podaj email: 
? add
Podaj imie: Franciszek
Podaj nazwisko: Nagórko
Podaj telefon: 
Podaj email: 
? list
1: Andrzej Nagórko  
2: Monika Nagórko  
3: Franciszek Nagórko  
? sort name
? list
1: Andrzej Nagórko  
3: Franciszek Nagórko  
2: Monika Nagórko  
? modify 1
Podaj imie: [Andrzej] 
Podaj nazwisko: [Nagórko] 
Podaj telefon: 
Podaj email: amn@...
? list
1: Andrzej Nagórko  amn@...
3: Franciszek Nagórko  
2: Monika Nagórko  
? remove 1
? list
3: Franciszek Nagórko  
2: Monika Nagórko  
? quit
Zapisałem 2 rekordy.
```

### Fragment funkcji main

```c++
int main(int argc, char* argv[])
{
	string filename;

	cout << "Podaj nazwę książki adresowej: "; 
	cin >> filename;

	Addressbook a;
	a.read(filename);

	cout << endl << "Odczytałem " << a.getAll().size() << " " << rekord(a.getAll().size()) << "." << endl;

	while(true) {
		string cmd;

		cout << "? "; cin >> cmd;

		if (cmd == "list") {
                        // ...
		} else if (cmd == "add") {
                        // ...
		} else if (cmd == "modify") {
			int id;
			cin >> id;
			Person &r = a.get(id);
			askForData(r);
		} else if (cmd == "remove") {
                        // ...
		} else if (cmd == "quit") {
			break;
		} else if (cmd == "sort") {
			string tmp; getline(cin,tmp);
			if (tmp == "" || tmp == " name") {
				sort(a.getAll().begin(), a.getAll().end());
			} else if (tmp == " surname") {
				sort(a.getAll().begin(), a.getAll().end(), 
					[](Person &l, Person &r) { return l.getSurname() <  r.getSurname(); });
			} else if (tmp == " phone") {
                                // ...
			} else if (tmp == " email") {
                                // ...
			} else {
				cout << "Nieznany parametr: " << tmp << " (dopuszczalne: name, surname, phone, email)"<< endl;
			}
		} else {
			cout << "Podaj instrukcję: list, add, modify, remove, sort, quit" << endl;
		}

	}

	a.write(filename);

	cout << "Zapisałem " << a.getAll().size() << " " << rekord(a.getAll().size()) << "." << endl;

	return 0;
}
```

## Zadania domowe

### Simple Address Book

Napisz i przetestuj program "Simple Address Book" zgodnie z powyższą specyfikacją.

### Sortowanie

Napisz implementacje algorytmów sortowania bąbelkowego i przez scalanie, implementując metody `bubble_sort` i `merge_sort` w poniższym programie.

```c++
#include <iostream>
#include <chrono>
#include <cstdio>
#include <random>
using namespace std;

void swap(int &a, int &b)
{
    int c = a; a = b; b = c;
}

// sortuje t[p] .. t[k - 1] - bez t[k] !
void bubble_sort(int t[], int p, int k)
{
    // DO ZAIMPLEMENTOWANIA
}

// sortuje t[p] .. t[k - 1] - bez t[k] !
void merge_sort(int t[], int p, int k)
{
    // DO ZAIMPLEMENTOWANIA
}

void test(int n)
{
    int t1[n], t2[n];
    
    for (int i = 0; i < n; i++) {
        t1[i] = t2[i] = rand();
    }

    cout << "Table size: " << n << endl;

    auto start = chrono::steady_clock::now();
    bubble_sort(t1, 0, n);
    auto end = chrono::steady_clock::now();

    auto diff_bubble = end - start;

    start = chrono::steady_clock::now();
    merge_sort(t2, 0, n);
    end = chrono::steady_clock::now();

    auto diff_merge = end - start;

    for (int i = 0; i < n - 1; i++) {
        if (t1[i] > t1[i + 1]) {
            cout << "  Wrong answer - bubble sort." << endl; break;
        }
        if (t2[i] > t2[i + 1]) {
            cout << "  Wrong answer - merge sort." << endl; break;
        }
    }
    
    cout << "  Bubble sort time: " << chrono::duration <double> (diff_bubble).count() << endl;
    cout << "  Merge sort time: " << chrono::duration <double> (diff_merge).count() << endl;
    cout << "  Ratio: " << (chrono::duration <double> (diff_bubble).count() / chrono::duration <double> (diff_merge).count()) << endl;
}

int main()
{
    test(100);
    test(1000);
    test(10000);
    test(20000);
    test(30000);
    test(50000);
    test(100000);
}
``` 

# <a name="z6"></a> Szóste zajęcia - 12 kwietnia 2017

## Stałe - modyfikator `const`

### Stałe zmienne :)

```c++
const int liczbaPowtorzen = 100;
const float pi = 3.14;
```

Stałej, zadeklarowanej w ten sposób używa się jak zmiennej. Słowo kluczowe *const* mówi, że wartość tej zmiennej nie jest modyfikowana. Próba podstawienia innej wartości zakończy się błędem kompilacji.

### *const* i wartości przekazywane przez zmienną (referencję)

Czasami chcemy przekazać referencję jako argument funkcji nie po to, by modyfikować wartość zmiennej lecz ze względu na wydajność. Kopiowanie wartości zmiennej może być czasochłonne, zwłaszcza, gdy operacja wykonywana jest wielokrotnie (np. milion razy na sekundę). Możemy wtedy użyć słowa kluczowego *const*, by uniemożliwić zmianę wartości przekazywanej zmiennej.

```c++
double Point::distanceTo(Point &p); // metoda może zmienić p, co nie jest pożądane
double Point::distanceTo(const Point &p); // metoda nie może zmienić wartości p
```

Jeżeli chcesz przekazać zmienną (obiekt) przez referencję a nie chcesz zmieniać jej wartości, powinieneś zawsze używać modyfikatora *const*.

Modyfikator *const* jest uznawany jako część typu i następujące dwie instrukcje deklarują różne metody klasy Point. W szczególności deklarując metodę (w pliku .h) i definiując ją (w pliku .cpp) sygnatury metod nie mogą się różnić - w obu trzeba powtórzyć słowo *const*.

### *const*, metody i ich skutki uboczne

Można użyć operatora *const*, by zadeklarować, że metoda nie zmienia obiektu. W następującej definicji metody distanceTo

```c++
double Point::distanceTo(const Point &p)
{
    double dx = getX() - p.getX();
    double dy = getY() - p.getY();
    double dz = getZ() - p.getZ();

    return sqrt(dx * dx + dy * dy + dz * dz);
}
```

jest problem: wywołujemy metodę getX() na obiekcie p, która być może obiekt ten modyfikuje. Za pomocą słowa kluczowego *const* możemy zadeklarować, że metoda nie modyfikuje obiektu i tylko takie metody można wywołać na obiektach zadeklarowanych jako *const*.

```c++
double Point::getX() const;
```

W takim przypadku słowo kluczowe const dopisujemy na końcu, po nawiasie zamykającym listę argumentów.

### *const* i zwracana wartość

Ostatnim miejscem, w którym możemy użyć modyfikatora *const* jest zwracana wartość:

```c++
const Point originPoint();
```

Obiekt zwrócony przez funkcję originPoint() nie może być modyfikowany.

## Technikalia

### Zapis i odczyt danych z pliku

#### Odczyt linijka po linijce

```c++
#include<iostream>
#include<fstream>
using namespace std;

int main(int argc, char* argv[])
{
	// Otwarcie pliku i wypisanie zawartości linijka po linijce
	fstream f;
	string l;
	int i = 0;

	f.open("test1.txt", ios::in);

	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku test1.txt" << endl;
		return 1;
	}

	while (getline(f,l)) {
		i++;
		cout << "Linia " << i << ": " << l << endl;
	}
	f.close();

	return 0;
}
```

#### Zapis na końcu pliku

```c++
#include<iostream>
#include<fstream>
using namespace std;

int main(int argc, char* argv[])
{
	// Zapis danych do pliku bez zamazywania zawartości
	fstream f;

	f.open("test2.txt", ios::out | ios::app);

	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku test2.txt" << endl;
		return 1;
	}

	for (int i = 1; i <= 10; i++) {
		f << i << " ";
	}
	f << endl;

	f.close();

	return 0;
}
```

#### Odczytanie, modyfikacja i zapis z powrotem

```c++
#include<iostream>
#include<fstream>
#include<vector>
using namespace std;

class Ulamek {
	int p,q;
public:
	Ulamek(int _p, int _q) : p(_p), q(_q) {}
	Ulamek() : Ulamek(0,1) {}

	Ulamek& operator*=(const Ulamek& rhs) {
		p = p * rhs.p;
		q = q * rhs.q;

		return *this;
	}

	friend ostream& operator<<(ostream&, const Ulamek&);
	friend istream& operator>>(istream&, Ulamek&);
};

ostream& operator<<(ostream& os, const Ulamek& u) {
	return os << u.p << "/" << u.q;
}

istream& operator>>(istream& is, Ulamek& u) {
	is >> u.p;
	char tmp; is >> tmp;
	is >> u.q;

	return is;
}

int main(int argc, char* argv[])
{
	fstream f;

	// Czytanie danych
	f.open("test3.txt", ios::in);
	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku test3.txt do odczytu: tworzę nowy plik." << endl;

		f.open("test3.txt", ios::out | ios::trunc);
		if (!f.is_open()) {
			cout << "Nie mogłem utworzyć pliku test3.txt" << endl;
			return 1;
		}
	}

	vector<Ulamek> dane;
	Ulamek tmp;
	while (f >> tmp) {
		dane.push_back(tmp);
	}
	f.close();

	cout << "Liczba odczytanych obiektów: " << dane.size() << "." << endl;

	// Modyfikacja danych
	for (Ulamek &u: dane) { // uwaga na konstrukcję pętli for i referencję
		u *= Ulamek(3,4);
	}
	dane.push_back(Ulamek(1,2));

	// Zapisanie danych
	f.open("test3.txt", ios::out);
	if (!f.is_open()) {

		cout << "Nie mogłem otworzyć pliku test3.txt do zapisu" << endl;
		return 1;
	}
	for (const Ulamek& u: dane) {
		f << u << endl;
	}
	f.close();

	return 0;
}
```

## Sortowanie

### Jak działają algorytmy sortowania?

Sortowanie bąbelkowe, sortowanie szybkie, sortowanie przez scalanie - zasady działania.

### Implementacja sortowania w STL

```c++
#include<iostream>
#include<fstream>
#include<vector>
#include<algorithm>
using namespace std;

class Ulamek {
	int p,q;
public:
	Ulamek(int _p, int _q) : p(_p), q(_q) {}
	Ulamek() : Ulamek(0,1) {}

	Ulamek& operator*=(const Ulamek& rhs) {
		p = p * rhs.p;
		q = q * rhs.q;

		return *this;
	}

	friend ostream& operator<<(ostream&, const Ulamek&);
	friend istream& operator>>(istream&, Ulamek&);

	bool operator<(const Ulamek& rhs) const {
		return p * rhs.q < rhs.p * q;
	}
};

ostream& operator<<(ostream& os, const Ulamek& u) {
	return os << u.p << "/" << u.q;
}

istream& operator>>(istream& is, Ulamek& u) {
	is >> u.p;
	char tmp; is >> tmp;
	is >> u.q;

	return is;
}

int main(int argc, char* argv[])
{
	fstream f;

	// Czytanie danych
	f.open("dane.txt", ios::in);
	if (!f.is_open()) {
		cout << "Nie mogłem otworzyć pliku dane.txt do odczytu." << endl;
		return 1;
	}

	vector<Ulamek> dane;
	Ulamek tmp;
	while (f >> tmp) {
		dane.push_back(tmp);
	}
	f.close();

	cout << "Liczba odczytanych obiektów: " << dane.size() << "." << endl;

	cout << "Przed sortowaniem: ";
	for (const Ulamek &u: dane) {
		cout << u << " ";
	}
	cout << endl;

	sort(dane.begin(), dane.end());

	cout << "Po sortowaniu: ";
	for (const Ulamek &u: dane) {
		cout << u << " ";
	}
	cout << endl;
	
	return 0;
}
```

Dla pliku `dane.txt`
```
0/1 2/3 2/1 5/2 1/1
```

Wynikiem działania programu jest
```
Liczba odczytanych obiektów: 5.
Przed sortowaniem: 0/1 2/3 2/1 5/2 1/1 
Po sortowaniu: 0/1 2/3 1/1 2/1 5/2 
```

## Projekt "Simple Address Book"

  Napisz aplikację służącą do zapamiętywania, wyszukiwania i aktualizacji danych adresowych - czyli książkę adresową.

### Use cases

  Aplikacja powinna pozwalać na wykonanie następujących czynności.

1. Otwarcie wcześniej utworzonej książki adresowej, dając możliwość przechowywania kilku różnych książek.
2. Przegląd zapisanych adresów, z możliwością sortowania ich po imieniu czy nazwisku.
3. Dodawanie nowych wpisów.
4. Modyfikację istniejących wpisów.
5. Kasowanie istniejących wpisów.

#### Specyfikacja

  Będzie to aplikacja obsługiwana z konsoli. Parametry polecenia do wykonania będzie pobierać z konsoli lub z [linii komend](http://c-for-dummies.com/blog/?p=630) ([linia komend w Windows](http://www.bleepingcomputer.com/tutorials/windows-command-prompt-introduction/)). Książkę adresową będzie przechowywać w pliku ([czytanie i zapis z pliku](http://www.cprogramming.com/tutorial/lesson10.html)). Nazwa pliku z wpisami jest jednym z parametrów wykonywanych poleceń.

  Każdy wpis w książce powinien zawierać pola "name", "surname", "email", "phone" (wypełnienie ich nie jest obowiązkowe). Można dodać pole "id" - identyfikator wpisu. Może ono być pomocne np. jako argument podawany przy usuwaniu wpisów z książki.

  Przykładowe polecenia.

1. `list` - wyświetla zawartość książki adresowej; dodanie `sort name` powoduje sortowanie wyświetlanych wpisów z książki po imionach.

2. `add` - dodaje nowy wpis do książki.

3. `modify <id>` - modyfikuje wpis o identyfikatorze <id>

4. `delete <id>` - usuwa wpis o identyfikatorze <id>

#### Projekt

  Zacznij od zaprojektowania klas i ich interfejsów.

  W mojej implementacji utworzyłem klasy

1. Person - obiekty reprezentują pojedyncze wpisy do książki. Klasa implementuje operatory << i >>, wykorzystywane do zapisu i odczytu rekordów.

2. Addressbook - reprezentuje książkę adresową. Zawiera obiekt z klasy `vector<Person>` przechowujący wpisy. Implementuje metody `read(nazwa pliku)` i `write(nazwa pliku)`, oraz metody pozwalające na odszukanie/modyfikację/usunięcie wpisu.

3. UI - klasa implementująca interfejs użytkownika; zawiera np. metodę tworzącą obiekt Person na podstawie odpowiedzi udzielonych przez użytkownika na zadane pytania (oczywiście z wykorzystaniem konsoli).

### Technikalia

* Zapisywanie do pliku

```c++
    vector<Person> bk;

    void write(string bookname) {
        ofstream bookfile;
        
        bookfile.open(bookname, ios::trunc);
        
        for (Person& p: bk) {
            bookfile << p;
        }
        
        bookfile.close();
    }
```

* Odczytywanie argumentów z linii komend

```c++
int main(int argc, char* argv[])
{
    UI iface;

    if (argc == 1 || (argc > 1 && string(argv[1]) == "help")) {
        iface.help(); 
        return 0;
    }
```

### Przykładowa sesja z programem

> $ g++ --std=c++11 addressbook.cpp -o abook

> $ ./abook ex

```
Simple Address Book 1.0

Opening a new address book 'ex'.

Contents:
```

> $ ./abook ex add

```
Simple Address Book 1.0

Opening a new address book 'ex'.

Enter contact information: 
Name: Andrzej
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex add

```
Simple Address Book 1.0

Read 1 book entries.

Enter contact information: 
Name: Monika
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex add

```
Simple Address Book 1.0

Read 2 book entries.

Enter contact information: 
Name: Franciszek 
Surname: Nagórko
Email: -
Phone: -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko - -
2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

> $ ./abook ex sort name

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko - -
3 Franciszek Nagórko - -
2 Monika Nagórko - -
```

> $ ./abook ex modify 1

```
Simple Address Book 1.0

Read 3 book entries.

Found address book entry: 1 Andrzej Nagórko - -

Enter updated contact information: 
Name: Andrzej
Surname: Nagórko
Email: amn@...
Phone: -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 3 book entries.

Contents:

1 Andrzej Nagórko amn@... -
2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

> $ ./abook ex delete 1

```
Simple Address Book 1.0

Read 3 book entries.

Removing address book entry: 1 Andrzej Nagórko amn@... -
```

> $ ./abook ex

```
Simple Address Book 1.0

Read 2 book entries.

Contents:

2 Monika Nagórko - -
3 Franciszek Nagórko - -
```

## Dodatek: rozwiązanie zadania domowego - klasa `Polynomial`

```c++
#include<iostream>
#include<vector>
using namespace std;

class Polynomial
{
    	vector<double> a;
      
public:
    	Polynomial() {}

    	double getA(int n) const {
		if (n >= a.size()) return 0;
		return a[n];
	}

    	void setA(int n, double x) {
		if (n >= a.size()) { a.resize(n+1,0); }
		a[n]=x;
	}
    
    	int deg() const {
		int d = a.size()-1;
		while (d>=0 && getA(d) == 0) { d--; }
		return d;
	}
    
    	Polynomial& operator+=(const Polynomial &q) {
		for (int i = 0; i <= deg() || i <= q.deg(); i++) {
			setA(i, getA(i) + q.getA(i));
		} 
		return *this;
	}

    	const Polynomial operator+(const Polynomial &q) const {
		Polynomial r(*this);
		r += q;
		return r;
	}

    	Polynomial& operator*=(const Polynomial &q) {
		for (int i = deg() + q.deg(); i >= 0; i--) {
			double x = 0;
			for (int j = 0; j <= i; j++) {
				x += getA(j) * q.getA(i-j);
			}
			setA(i, x);
		}
		return *this;
	}

    	const Polynomial operator*(const Polynomial &q) const {
		Polynomial r(*this);
		r *= q;
		return r;	
	}

    	Polynomial& operator-=(const Polynomial &q) {
		for (int i = 0; i <= deg() || i <= q.deg(); i++) {
			setA(i, getA(i) - q.getA(i));
		} 
		return *this;
	}
    	
	const Polynomial operator-(const Polynomial &q) const {
		Polynomial r(*this);
		r -= q;
		return r;	
	}

    	bool operator==(const Polynomial &q) const {
		for (int i = 0; i <= deg() || i <= q.deg(); i++) {
			if (getA(i) != q.getA(i)) return false;
		}
		return true;
	}

   	bool operator!=(const Polynomial &q) const {
		return !(*this == q);
	}

    	double v(double x) const {
		double r = 0;
		for (int i = deg(); i >= 0; i++) {
			r *= x;
			r += getA(i);
		}
		return r;
	}
    
    	friend ostream& operator<<(ostream&, const Polynomial&);        
};

ostream& operator<<(ostream& os, const Polynomial& p) {
	bool first = true;
	for (int i = p.deg(); i >= 0; i--) {
		if (!first) {
			if (p.getA(i) < 0) {
				os << " - " << (-p.getA(i));
			} else {
				os << " + " << p.getA(i);
			}
		} else {
			os << p.getA(i);
		}
		first = false;
		if (i > 1) {
			os << "x^" << i;
		} else if (i == 1) {
			os << "x";
		} else {
		}
	}
	return os;
}

void div(const Polynomial &W, const Polynomial &P, Polynomial &Q, Polynomial &R);

int main()
{
    Polynomial p, q;

    p.setA(2,3); p.setA(1,4); p.setA(0,-5);
    cout << p << endl;                         // wypisuje 3x^2 + 4x -5

    q.setA(1,2); q.setA(0,3);
    cout << q << endl;                         // wypisuje 2x + 3

    // wypisuje (3x^2+4x-5)*(2x+3)=6x^3 + 17x^2 + 2x - 15
    cout << "(" << p << ")*("<<q<<")="<<(p*q)<<endl;
}
```

# <a name="z5"></a> Piąte zajęcia - 5 kwietnia 2017

### Polimorfizm

```c++
class Shape
{
public:
    virtual void draw(Display) = 0;
};

class Figure
{
    virtual ostream& output(ostream&) const = 0;
    
public:
    virtual double area() = 0;
    
    virtual Figure* scale(double) = 0;
    virtual Figure* translate(double, double) = 0;
    virtual Figure* rotate(double) = 0;
    
    friend ostream& operator<<(ostream& os, const Figure& f);
};

class Point : public Figure, public Shape;
class Square : public Figure, public Shape;

int main(int argc, char ** argv)
{
    Square s1(Point(0.0, 0.0), 20.0);
    s1.translate(-10.0, -10.0);
 
    Square s2(Point(0.0, 0.0), 20.0);
    s2.translate(-10.0, -10.0);
    s2.scale(2.0);

    Point p1(0.0, 0.0);
    p1.translate(50.0, 0);

    Display d;
    d.init();

    while (true) {
        d.clear();
        s1.draw(d);
        s2.draw(d);
        p1.draw(d);
        d.show();

        usleep(10000);  

        s1.rotate(0.02);
        s2.rotate(-0.02);
        p1.rotate(0.02);
    }
}
```

Ponieważ obie klasy Point i Square implementują ten sam interfejs Figure (tzn. dziedziczą z tej samej klasy Figure), można je w pewien sposób traktować jako obiekty klasy Figure. Po co? Wyobraźmy sobie, że chcemy napisać kod rysujący nasze figury. Będzie on implementowany przez poniższą klasę.

```c++
class Display
{
public:
    void init();
    void close();
    void show();
    
    void drawPoint(double, double);
    void drawLine(double, double, double, double);
    void clear();
};
```

Jest to przykład minimalny. Metoda init() otwiera okno, w którym rysowane będą obiekty. Metoda close() je zamyka. Metoda show() wyświetla narysowaną zawartość w okienku. Metody drawPoint, drawLine i clear rysują punkt o podanych współrzędnych, odcinek o podanych końcach i czyszczą zawartość okna.

Będziemy chcieli, by nasze figury implementowały metodę draw(), rysującą je na ekranie.

Nie żądamy, by każda figura "umiała się" narysować. Będą to umiały te figury, które implementują interfejs Shape.

```c++
class Shape
{
public:
    virtual void draw(Display) = 0;
};
```

Wykorzystamy mechanizm dziedziczenia wielokrotnego.

```c++
class Point : public Figure, public Shape
{
  // ...
```

Deklaracja ta mówi, że klasa Point dziedziczy zarówno z klasy Figure i klasy Shape - w szczególności implementuje metody tam oznaczone jako abstrakcyjne.

Działanie polimorfizmu widzimy w poniższym przykładzie.

```c++
const int n = 5;

int main(int argc, char ** argv)
{
    Figure* f[n];
    
    f[0] = new Square(Point(), 20.0);
    f[0] -> translate(-10.0, -10.0);
    
    f[1] = new Square(*static_cast<Square*>(f[0]));
    f[1] -> scale(2.0);
    
    f[2] = new Square(*static_cast<Square*>(f[0]));
    f[2] -> scale(4.0);
    
    f[3] = new Point(50.0, 50.0);

    f[4] = new Point(70.0, 70.0);
    
    Display d;
    d.init();

    while (true) {
        d.clear();
        for (int i = 0; i < n; i++) {
            dynamic_cast<Shape*>(f[i]) -> draw(d);
        }
        d.show();

        usleep(10000);  

        double m = 1.0;
        for (int i = 0; i < n; i++) {
            f[i] -> rotate(m * 0.02);
            m = -m;
        }
    }
}
```

### Projekt - zaprojektuj i zaimplementuj własną klasę

Zaimplementuj metody poniższej klasy

```c++
class Polynomial
{
    vector<double> a;
      
public:
    Polynomial();

    double getA(int) const;
    void setA(int, double);
    
    int deg() const;
    
    Polynomial& operator+=(const Polynomial &q);
    const Polynomial operator+(const Polynomial &q) const;

    Polynomial& operator*=(const Polynomial &q);
    const Polynomial operator*(const Polynomial &q) const;

    Polynomial& operator-=(const Polynomial &q);
    const Polynomial operator-(const Polynomial &q) const;

    bool operator==(const Polynomial &q) const;
    bool operator!=(const Polynomial &q) const;

    double v(double x) const;
    
    friend ostream& operator<<(ostream&, const Polynomial&);        
};

void div(const Polynomial &W, const Polynomial &P, Polynomial &Q, Polynomial &R);

int main()
{
    Polynomial p, q;

    p.setA(2,3); p.setA(1,4); p.setA(0,-5);
    cout << p << endl;                         // wypisuje 3x^2 + 4x -5

    q.setA(1,2); q.setA(0,3);
    cout << q << endl;                         // wypisuje 2x + 3

    // wypisuje (3x^2+4x-5)*(2x+3)=6x^3 + 17x^2 + 2x - 15
    cout << "(" << p << ")*("<<q<<")="<<(p*q)<<endl;
}

```
* [Klasa vector](http://cpp0x.pl/kursy/Kurs-STL-C++/Kontener-tablicy-std-vector/119)

# <a name="z4"></a> Czwarte zajęcia - 22 marca 2017

* Sterta i stos; zmienne lokalne, pamięć alokowana i zwalniana dynamicznie; `new` i `delete`; wskaźniki; dereferencja; przekazanie argumentu przez wartość i przez zmienną
* Struktura danych: stos (liczb całkowitych)

```c++
class Stack
{
    class Element
    {
        public:
            Element* prev;
            float value;
    };

    Element* t;
    
public:
    Stack();    // inicjalizuje pusty stos
    ~Stack();   // kasuje wszystkie elementy
    
    void pop();   // kasuje gorny element stosu
    float top();  // zwraca wartosc na gorze stosu
    
    bool empty();     // true = stos jest pusty
    void push(float); // umieszcza wartosc na wierzcholku stosu
};
```

* Kalkulator działający w odwrotnej notacji polskiej

```c++
#include<stdlib.h>

int main()
{
    Stack s;
    
    while (!cin.eof()) {
        string token;
        cin >> token;
        
        if (token == "+") {
            float l, r;
            
            r = s.top(); s.pop();
            l = s.top(); s.pop();
            
            s.push(l + r);
        } else if (token == "*") {
            float l, r;
            
            r = s.top(); s.pop();
            l = s.top(); s.pop();
            
            s.push(l * r);
        } else if (token == "=") {
            cout << s.top() << endl;
        } else {
            s.push(atof(token.c_str()));
        }
    }
}
```

Test przykładowy: po wpisaniu z konsoli

> 2 3 + 4 * =

program powinien wypisać

> 20

### Zadanie domowe

Zaprojektuj i zaimplementuj strukturę klasę, której obiekty reprezentują elementy listy dwukierunkowej.

# <a name="z3"></a> Trzecie zajęcia - 15 marca 2017

### Operatory

* [Operator Overloading Guidelines](http://courses.cms.caltech.edu/cs11/material/cpp/donnie/cpp-ops.html)

Zaimplementuj metody klasy o następującym interfejsie, reprezentującej liczby wymierne

```c++
class Ulamek {
  int l, m; // licznik , mianownik 
public:
  Ulamek ();
  Ulamek(int _l, int _m);
  Ulamek& operator+=(const Ulamek &w);
  Ulamek operator+(const Ulamek &w);
  friend ostream& operator<<(ostream& os, const Ulamek &w);
};
```

Masz do zaimplementowania metody

```c++
Ulamek :: Ulamek ()
Ulamek::Ulamek(int _l, int _m)
Ulamek& Ulamek::operator+=(const Ulamek &w) 
Ulamek Ulamek::operator+(const Ulamek &w) 
ostream& operator <<(ostream& os, const Ulamek &w)
```

Klasa powinna być zaimplementowana tak, by efektem wykonania instrukcji

```c++
Ulamek a(3,8), b(1,8); cout << (a + b) << endl;
```

było

```c++
32 / 64
```

### ABC - Abstract Base Class (interfejs, abstrakcyjna klasa bazowa)

Zaprojektujemy klasy, których obiekty reprezentować będą figury geometryczne dobrze znane ze szkoły - koła, okręgi, trójkąty, czworokąty, prostokąty, kwadraty, deltoidy i inne.

Naszym życzeniem jest, by figury te można było skalować, przesuwać i obracać, obliczać ich pole a w przyszłości - rysować na ekranie.

Nasze życzenia spełni klasa, której interfejs wygląda w następujący sposób.

```c++
class Figure
{
public:
    double area();
    
    void scale(double);
    void translate(double, double);
    void rotate(double);
};
```

Krótki namysł pokazuje problem, w jaki sposób reprezentować tak różne figury jak okrąg czy deltoid. Przychodzi nam tu z pomocą mechanizm dziedziczenia. Pozwala on nam wychwycić cechy wspólne różnych klas (ale mających cechy wspólne) w jednej klasie nadrzędnej, nazywanej interfejsem. Z zasady interfejs powinien być klasą abstrakcyjną, w której nie implementuje się żadnych metod. Wymaga to dodania kilku ozdobników do powyższego kodu.

```c++
class Figure
{
public:
    virtual double area() = 0;
    
    virtual Figure* scale(double) = 0;
    virtual Figure* translate(double, double) = 0;
    virtual Figure* rotate(double) = 0;
};
```
Zmieniliśmy jednocześnie typ zwracany przez metody modyfikujące z void na Figure*, by można było metody te wywoływać łańcuchowo. Dlaczego z * (czyli z użyciem wskaźnika)? Wyjaśni to następne pojęcie - polimorfizmu.

Na razie zobaczmy, jak deklarować różne klasy implementujące ten interfejs:

```c++
class Point : public Figure
{
    double x, y;
        
public:
    Point(double _x, double _y) {
        x = _x; y = _y;
    }

    Point() : Point(0.0, 0.0) {
    }
    
    virtual double area();
    virtual Figure* scale(double k);
    virtual Figure* translate(double dx, double dy);
    virtual Figure* rotate(double alpha);
    
    double distanceTo(Point p)
    {
        double dx = x - p.x;
        double dy = y - p.y;
        
        return sqrt(dx*dx + dy*dy);
    }
    
    double getX() const { return x; }
    double getY() const { return y; }
};

class Square : public Figure
{
    Point a,b,c,d;
        
public:
    Square(Point p, double x) {
        a = b = c = d = p;
        
        b.translate(x,0);
        c.translate(x,x);
        d.translate(0,x);
    }
    
    virtual double area();
    virtual Figure* scale(double k);
    virtual Figure* translate(double dx, double dy);
    virtual Figure* rotate(double alpha);
};

```

Implementacje metod area, scale, translate, rotate zostały tu pominięte, można je znaleźć w repozytorium. Klasa Point ma dodane dobrze znane metody dostępowe getX(), getY() oraz metode distanceTo(). Jak użyć takiego kodu?

```c++
int main()
{
    Point f(1.0, 2.0);
    Square g(f, 20.0);
    
    f.translate(5.0, 5.0);
    g.scale(0.5);
    
    cout << f << " pole: " << f.area() << endl;
    cout << g << " pole: " << g.area() << endl;
}
```

Powyższy kod zakłada, że dla klas Point i Square został zaimplementowany operator<<.

### Zadanie

Dopisz do pliku `figures.cpp` klasy Circle i Line implementujące interfejs Figure tak, by kod kompilował się z następującą funkcją `main`.

```c++
int main(int argc, char ** argv)
{
    Figure* f = new Square(Point(10.0, 20.0), 30.0);
    Figure* g = new Point(-5.0, 15.0);

    cout << *f << " ma pole " << f -> area() << endl;
    cout << *g << " ma pole " << g -> area() << endl;

    // Napisz klasy Circle i Line powyżej tak, by poniższy kod się kompilował

    Figure* c = new Circle(Point(40.0, 50.0), 5.0);
    c -> translate(10.0, 5.0);
    c -> rotate(0.5);
    cout << *c << endl;

    Figure* l = new Line(Point(5.0, 7.0), Point(3.0, 2.0));
    l -> rotate(-0.2);
    l -> translate(3.0, 5.0);
    cout << *l << endl;    
}

```

# <a name="z2"></a> Drugie zajęcia - 8 marca 2017

- Klasy - prezentacja

- Implementacja klasy Point w 2D

```c++
#include<iostream>
#include<math.h>
using namespace std;

class Point
{
    double x, y;

public:
    Point() {}
    Point(double _x, double _y)
    {
        x = _x;
        y = _y;
    }

    ~Point() {}

    void setX(double _x) { x = _x; }
    void setY(double _y) { y = _y; }

    double getX() { return x; }
    double getY() { return y; }

    friend istream& operator>>(istream&, Point&);
};

ostream& operator<<(ostream &o, Point p)
{
    o << "(" << p.getX() << "," << p.getY() << ")";

    return o;
}

istream& operator>>(istream &i, Point &p)
{
    i >> p.x;
    i >> p.y;

    return i;
}

double area_under(Point a, Point b)
{
    return (b.getX() - a.getX()) * (a.getY() + b.getY()) / 2.0;
}

double area(Point a, Point b, Point c)
{
    return fabs(area_under(a,b) + area_under(b,c) + area_under(c,a));
}

int main()
{
    Point p;
    Point q(2.0, 2.0);
    Point r(0.0, 3.0);

    cout << "Podaj wspolrzedne punktu p: ";
    cin >> p;

    cout << "Punkty: " << p << " " << q << " " << r << endl;
    cout << "Pole: " << area(p,q,r) << endl;

    return 0;
}
```

### Zadanie 

Zaprojektuj i zaimplementuj klasę `Plane`, której obiekty reprezentują płaszczyzny w 3D. Specyfikacja klasy:

```c++
class Plane {
public:
	Plane(Point A, Point B, Point C);
	moveTo(Point P);
	distanceFrom(Point P);
	parallelTo(Plane &P);
};
```

(Trzeba uzupełnić sekcję prywatną i napisać kod implementujący podane metody.)

Będzie potrzebna klasa `Point` implementująca punkty w 3D. Możesz ją stworzyć uzupełniając brakujące fragmenty poniższego kodu.

```c++
#include<iostream>
#include<math.h>
using namespace std;

class Point
{
public:
    Point() {}
    Point(double _x, double _y, double _z)
    {
        // ...
    }

    ~Point() {}

    void setX(double _x) { }  // ...
    void setY(double _y) { }  // ...
    void setZ(double _z) { }  // ...
    
    double getX() { }  // ...
    double getY() { }  // ...
    double getZ() { }  // ...
    
    double distanceTo(Point p) {
        // ...
    }
    
    friend istream& operator>>(istream&, Point&);
};

ostream& operator<<(ostream &o, Point p)
{
    // ...
    
    return o;
}

istream& operator>>(istream &i, Point &p)
{
    // ...
        
    return i;
}


double area(Point a, Point b, Point c)
{
    double ab = a.distanceTo(b);
    double bc = b.distanceTo(c);
    double ac = a.distanceTo(c);
    
    double p = (ab + bc + ac) / 2.0;
    
    return sqrt(p * (p - ab) * (p - ac) * (p - bc)); // wzór Herona
}

int main()
{
    Point p;
    Point q;
    Point r;

    cout << "Podaj wspolrzedne punktu p: ";
    cin >> p;
    cout << "Podaj wspolrzedne punktu q: ";
    cin >> q;
    cout << "Podaj wspolrzedne punktu r: ";
    cin >> r;

    cout << "Punkty: " << p << " " << q << " " << r << endl;
    cout << "Pole: " << area(p,q,r) << endl;

    return 0;
}
```

Powyższy kod po uzupełnieniu i wykonaniu dla punktów (1,0,0), (0,1,0), (0,0,1) powinien wypisać 0.866025 (jest to trójkąt równoboczny o boku długości pierwiastek z dwóch).

## <a name="z1"></a> Pierwsze zajęcia - 1 marca 2017

Przed następnymi zajęciami każdy z Państwa powinien wykonać następujące czynności (z czego większość prawdopodobnie została wykonana podczas zajęć).

1. Założyć konto na [GitHub](https://github.com)-ie i zgłosić je do mnie (konieczne, by dostali Państwo uprawnienia do edycji).
1. Zainstalować i zapoznać się ze środowiskiem Code::Blocks.
1. Założyć konto na stronie [MAIN2](https://main2.edu.pl).
1. Rozwiązać zadanie <strong>Liczby pierwsze</strong> i przetestować rozwiązanie w serwisie MAIN2.
1. Umieścić rozwiązanie w [[odpowiednim katalogu w repozytorium|Organizacja repozytorium]].