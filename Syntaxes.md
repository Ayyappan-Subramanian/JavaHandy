1. **STRING**

To have only alphabets - str.replaceAll("\[^a-zA-Z]", "");

To have only alphanumeric - str.replaceAll("\[^a-zA-Z0-9]", "")



s.length(); s.charAt(i); s.substring(l, r); s.equals(other); s.indexOf('a');

char c = str.toCharArray();



**2. StringBuilder**

StringBuilder sb = new StringBuilder(); sb.append("abc"); sb.deleteCharAt(i); sb.reverse(); sb.toString();



**3. HashMap**

map.values() - to get all the values



For Iterating through HashMap

for (Map.Entry<String, Integer> entry : map.entrySet()) {

&#x20;   System.out.println(entry.getKey() + " -> " + entry.getValue());







**WRAPPER CLASS UTILITY METHODS THAT I FREQUENTLY USE**

Converting a String number/primitive int into an Integer

String num = "10";

int num = 10;



**Boxing and Unboxing**

Integer X = Integer.valueOf(num);

int z = Integer.parseInt(num);



**int to String**

str = String.valueOf(num);



**Converting an Object into int**

int x = obj.intValue();



**Converting an object into String**

String s = obj.toString();



Integer i1, i2

i1.compareTo(i2); // -1 if lesser, 0 if equal, 1 if greater



Integer.max(n1, n2);

Integer.min(n1, n2);

Integer.sum(n1, n2);

Integer.MAX\_VALUE;

Integer.MIN\_VALUE



\-----------------------



**STREAMS**



Intermediate operations are not executed (Lazy Execution) until a terminal operation like Collect is called.



1. Filter (Uses Predicate returns Boolean)

.filter(n -> n % 2 == 0)

.filter(e -> "ENGINEERING".equals(e.getDepartment()))



2\. Map (get into one type and transform into other type)

.map(name -> name.length())

.map(user -> user.getEmail())

.map(email -> email != null ? email : "No Email")



3\. Sort

.sorted() //if comparable

.sorted(Comparator.comparingInt(User::getAge)

.sorted(Comparator.reverseOrder())

.sorted(Comparator.comparing(User::getAge);

.sorted(Comparator.comparingInt(String::length).reverse())



4\. Distinct - remove duplicates

.distinct()



5\. Collect - converting stream to a collection

.collect(Collectors.toList())

.collect(Collectors.toSet())

.collect(Collectors.joining(", ")) //Apple, Banana, Mango

.collect(Collectors.groupingBy(Employee::getDepartment, Collectors.toList()) //returns Map<k,V> where k is department and v is list of employees grouped by department



6\. Find First and Any

.findFirst()

.findAny()



7\. Count - count() //returns a long



8\. All match and any match - returns boolean

.anyMatch(n -> n >4)

.allMatch(n -> n > 0)



**9. Min and Max**

Optional<Integer> max = numbers.stream()

&#x20;   .max(Comparator.naturalOrder());



Optional<Integer> min = numbers.stream()

&#x20;   .min(Comparator.naturalOrder());



Optional<User> youngestUser = users.stream()

&#x20;   .min(Comparator.comparingInt(User::getAge));



Optional<User> youngestUser = users.stream()

&#x20;   .min(Comparator.comparing(User::getDepartment));



.Collectors.mapBy(Comparator.comparing(Employee::getSalary)); //if you are using mapping or groupingBy before





**For Primitive**

int max = numbers.stream()

&#x20;   .mapToInt(v -> v) // Convert to IntStream

&#x20;   .max()            // Built-in max

&#x20;   .orElse(0);





Collectors.averagingDouble(Employee::getSalary)

Collectors.mapBy(Comparator.comparing(Employee::getSalary));

Collectors.counting



Map<x,X> m is there

m.entrySet().stream()



\----------------------



**SCANNER AND FILE READER**



Scanner sc = new Scanner(System.in); //Whatever inside the brackets define the source of the input

int num = sc.nextInt();

String str = sc.nextLine(); //no need to parse just mention suitable method for each data type



//Example - 2

File file = new File("data.txt");

Scanner sc = new Scanner(file);

