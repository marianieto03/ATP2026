# TPC4 - Application for manipulating lists of integers

## María Nieto Sánchez E13568
<img width="86,4" height="131,9" alt="Foto2026" src="https://github.com/user-attachments/assets/56772ba2-43e9-4735-b1fa-2817da6eaa4a" />

## Summary
## Summary
This project consists of an application that allows the manipulation of a list of integers through a menu. The user selects an option by entering the corresponding number; the application performs the operation, displays the result, and returns to the menu until option 0 (Exit) is chosen.

The application stores the current list in an internal variable, `lista_interna`, which begins as empty. Options 1 and 2 replace this list with a new one: the first generates random numbers between 1 and 100 (using `random.randint`), while the second reads numbers entered by the user. In both cases, the user specifies the desired number of elements. 
The remaining options calculate the sum, the average, the maximum and minimum elements, determine whether the list is sorted in ascending or descending order, and search for the position of a specific element (returning -1 if it does not exist).

Each operation is implemented as a distinct function—developed during practical classes—namely `somaLista`, `mediaLista`, `maiorLista`, `menorLista`, `estaOrdenadaCD`, and `indiceDe`, alongside `crearListaAleatoria` and `leLista` for list creation. The menu is managed by a `while` loop, and the options are handled via an `if/elif/else` structure.

To prevent errors, the application checks whether the list is empty before executing options 3 through 9; if it is, the user is notified. If an option not present in the menu is entered, an "invalid option" message is displayed. Upon exiting, the application shows a farewell message along with the list as it exists at that moment.

## Results List
[TPC4.py](https://github.com/user-attachments/files/36206448/TPC4.py)
import random

def crearListaAleatoria(N):
    lista = []
    for _ in range(N):
        lista.append(random.randint(1,100))
    return lista

def leLista(N):
    lista = []
    for _ in range(N):
        x = int(input("Número: "))
        lista.append(x)
    return lista 

def somaLista(lista):
    contador = 0
    for elemento in lista:
        contador += elemento
    return contador

def mediaLista(lista):
    med = somaLista(lista)
    return med / len(lista)

def maiorLista(lista):
    mayor = lista[0]
    for p in lista:
        if p > mayor:
            mayor = p
    return mayor 

def menorLista(lista):
    menor = lista[0]
    for p in lista:
        if p < menor:  
            menor = p
    return menor

def estaOrdenadaCD(lista, ordem):
    if ordem == "C":
        for i in range(len(lista) - 1):
            if lista[i] > lista[i+1]:
                return False
    elif ordem == "D":
        for i in range(len(lista) - 1):
            if lista[i] < lista[i+1]:
                return False
    return True

def indiceDe(lista, elem):
    for i in range(len(lista)):
        if lista[i] == elem:
            return i
    return -1 

def menu():
    print("\n -- MENÚ --")
    print("(1) Crear lista aleatoria")
    print("(2) Leer lista")
    print("(3) Suma")
    print("(4) Media")
    print("(5) Mayor")
    print("(6) Menor")
    print("(7) Ordenada por orden creciente")
    print("(8) Ordenada por orden decreciente")
    print("(9) Buscar elemento")
    print("(0) Salir")

lista_interna = []
opcion = -1

while opcion != 0:
    menu()
    opcion = int(input("Introduce una opción: "))

    if opcion == 1:
        n = int(input("¿Cuántos elementos desea la lista aleatoria?"))
        lista_interna = crearListaAleatoria(n)
        print("Lista creada:", lista_interna)

    elif opcion == 2:
        n = int(input("¿Cuántos elementos desea introducir?"))
        lista_interna = leLista(n)
        print("Lista leída:", lista_interna)

    elif opcion == 3:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else:
            print("Suma de los elementos:", somaLista(lista_interna))

    elif opcion == 4:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else:
            print("Media de los elementos:", mediaLista(lista_interna))

    elif opcion == 5:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else:
            print("Elemento mayor:", maiorLista(lista_interna))

    elif opcion == 6:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else:
            print("Elemento menor:", menorLista(lista_interna))

    elif opcion == 7:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else: 
            if estaOrdenadaCD(lista_interna, "C"):
                print("Sí")
            else: 
                print("No")

    elif opcion == 8:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else: 
            if estaOrdenadaCD(lista_interna, "D"):
                print("Sí")
            else: 
                print("No")

    elif opcion == 9:
        if len(lista_interna) == 0:
            print("La lista está vacia. Crea o lee una lista.")
        else:
            elem = int(input("Elemento a buscar: "))
            print("Posición:", indiceDe(lista_interna, elem))

    elif opcion == 0:
        print("Lista guardada:", lista_interna)

    else:
        print("Opción no válida. Intántelo de nuevo")

