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
