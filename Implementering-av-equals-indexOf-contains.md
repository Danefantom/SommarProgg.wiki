För att equals ska fungera som förväntat:
överskugga i klassen.

if (list.contains(new Book("9780345917430", null, null))) {
System.out.println("Boken finns");
}
Anm. Om man vill använda det sökta
Book
-objektet kan man istället anropa
indexOf.int index = list.indexOf(new Book(’’9780345917430’’, null, null));
if (index != -1) ){
System.out.println(list.get(index));
}