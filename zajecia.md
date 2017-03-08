## Drugie zajęcia - 8 marca 2017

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

## Pierwsze zajęcia - 1 marca 2017

Przed następnymi zajęciami każdy z Państwa powinien wykonać następujące czynności (z czego większość prawdopodobnie została wykonana podczas zajęć).

1. Założyć konto na [GitHub](https://github.com)-ie i zgłosić je do mnie (konieczne, by dostali Państwo uprawnienia do edycji).
1. Zainstalować i zapoznać się ze środowiskiem Code::Blocks.
1. Założyć konto na stronie [MAIN2](https://main2.edu.pl).
1. Rozwiązać zadanie <strong>Liczby pierwsze</strong> i przetestować rozwiązanie w serwisie MAIN2.
1. Umieścić rozwiązanie w [[odpowiednim katalogu w repozytorium|Organizacja repozytorium]].