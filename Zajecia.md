# <a name="z10"></a> Dziesiąte zajęcia - 24 maja 2017

## Projekty - terminy konsultacji

Ustalam trzy dodatkowe terminy konsultacji dotyczących projektów:

1. 25.05.2017 (czwartek), 12:15-13:45
1. 1.06.2017 (czwartek), 12:15-13:45 
1. 6.06.2017 (wtorek), 11:15-12:45

Konsultacje odbędą się na wydziale MIM UW w pokoju 5460.

## Egzamin

Termin egzaminu to 14 czerwca (środa), w godz. 16-19.

Na [[odpowiedniej stronie|egzamin]] znajdą Państwo wymagania egzaminacyjne.

## Projekt - Dynablaster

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