## <a name="z6"></a> Szóste zajęcia - 12 kwietnia 2017

## Stałe - modyfikator `const`

## Stałe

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


## <a name="z5"></a> Piąte zajęcia - 5 kwietnia 2017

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

## <a name="z4"></a> Czwarte zajęcia - 22 marca 2017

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

## <a name="z3"></a> Trzecie zajęcia - 15 marca 2017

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

## <a name="z2"></a> Drugie zajęcia - 8 marca 2017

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