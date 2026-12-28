

#### Streams work flow :  

	SOURCE ----> INTERMEDIATE OPERATOR -->  TERMINAL OPERATOR



## Creating stream : 

```java

/*  
    1. Creating Streams from Collections API        It has streams() method*/  
List<String> fruits = Arrays.asList("Apple", "Banana", "Orange", "Strawberry");  
fruits.stream().forEach(System.out::println);  
  
// =========================================================================
  
/*  
    2. Creating streams from Array        It has Arrays.streams() method */int [] numbers = {1,2,3,4,5};  
IntStream numberStream = Arrays.stream(numbers);  
numberStream.forEach(System.out::println);  
  
// =========================================================================
  
/*  
    3. Creating streams from individual elements        using Stream.of() method */Stream<String> vegetableStream = Stream.of("tomato", "potato", "carrot");  
vegetableStream.forEach(System.out::println);  
  
// ===========================================================================
  
/*  
    4. Generating streams using Streams.generate() method */Stream<String> generatedInfinityStream = Stream.generate(() -> "Hello World");                      //generates infinity times  
Stream<String> generatedStream = Stream.generate(() -> "Hello World").limit(5);     //generates upto limit of 5  
generatedStream.forEach(System.out::println);  
  
// ===========================================================================
  
/*  
    5. Creating streams using Stream.iterate() method        Example : Generate numbers starting from 5 */Stream<Integer> intStream = Stream.iterate(5, n -> n + 1).limit(5);  
intStream.forEach(System.out::println);
```


### Intermediate Operation : 

```java


// FILTER => it filters the condition from the stream items  
List<String> NameList = Arrays.asList("Akarshan", "Adityan", "Hariprasath");  
List<String> NamesStratingWithA = NameList.stream().filter(name -> name.startsWith("A")).collect(Collectors.toList());  
System.out.println(NamesStratingWithA);  
  
  // ======================================================================
  
// MAP => It transforms the stream items  
List<String> namesList = Arrays.asList("Akarshan", "Adityan", "Hariprasath"); 

List<String> capitalNamesList1 = namesList.stream().map(name -> name.toUpperCase()).collect(Collectors.toList());  

List<String> capitalNamesList = namesList.stream().map(String::toUpperCase).collect(Collectors.toList());  

System.out.println(capitalNamesList);  
System.out.println(capitalNamesList1);  

  // ======================================================================
  
// SORTED => Sorts in natural / needed order using Comparator  
List<Integer> unsortedNumber = Arrays.asList(11, 2, 32, 14, 05); 
 
List<Integer> sortedNumber = unsortedNumber.stream().sorted().collect(Collectors.toList());  

List<Integer> reverseSortedNumber = unsortedNumber.stream().sorted(Comparator.reverseOrder()).collect(Collectors.toList());  

System.out.println(sortedNumber);  
System.out.println(reverseSortedNumber); 

  // ====================================================================== 
  
// DISTINCT => to get the distinct elements from the stream elements  
List<Integer> num = Arrays.asList(1, 2, 1, 4, 5, 6, 1); 
 
List<Integer> uniqueNum = num.stream().distinct().collect(Collectors.toList());  

System.out.println(uniqueNum);

```



### Terminal Operation : 

```java

// forEach() => Iterates and performs needed action  
List<Integer> num = Arrays.asList(1, 2, 1, 4, 5, 6, 1);  
num.stream().forEach(System.out::println);  
  
    // ======================================================================
    
// collect() => collects the stream output in needed list or set like that  
List<Integer> num1List = Arrays.asList(1, 2, 1, 4, 5, 6, 1);  
List<Integer> numListLessThan2 = num1List.stream().filter(n -> n<=2).collect(Collectors.toList());  
System.out.println(numListLessThan2);  

    // ======================================================================
  
// count() => to count the stream output  
List<Integer> num1Listt = Arrays.asList(1, 2, 1, 4, 5, 6, 1);  
long countOfItemsLessThan2 = num1Listt.stream().filter(n -> n<=2).count();  
System.out.println(countOfItemsLessThan2);  

  // ======================================================================
  
// reduce() => Combines values to a single value  
List<Integer> ListToBeAdded = Arrays.asList(1, 2, 1, 4, 5, 6, 1);  
int sumOfNumbers = ListToBeAdded.stream().reduce(0, Integer::sum);  
System.out.println(sumOfNumbers);

```

