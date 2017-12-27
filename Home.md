Welcome to the RestAssuredTest wiki!

### Q. REST Assured - Generic List deserialization?
### Ans. 
    Person[] persons = given().when().get("person/").as(Person[].class);
                            OR
     List<Entity> list = new ArrayList<>();
     list = given()
            .contentType(CONTENT_TYPE)
        .when()
            .get(getRestOperationPath())
        .then()
            .extract().body().as(list.getClass());

### Q.Rest Assured - can't POST with Parameters and Body.
### Ans.
        given().queryParam("name, "value").body(..).when().post(..);

### Q.
How can I check with rest-assured (2.4.0) if the response json is an empty list?

Given the response [] (with header content-type=application/json) I tried:

.body(Matchers.emptyArray()) // expected: an empty array, actual: []
.body("/", Matchers.emptyArray()) // invalid expression /
.body(".", Matchers.emptyArray()) // invalid expression .

### Ans.

.body("", Matchers.hasSize(0))
or

.body("$", Matchers.hasSize(0))
or

.body("isEmpty()", Matchers.is(true))

### Q. RestAssured: How to check the length of json array response?
### Ans.
I have an endpoint that returns a JSON like:

[
{"id" : 4, "name" : "Name4"},
  {"id" : 5, "name" : "Name5"}
]

public class FooDto {
      public int id;
      public String name;
 }

@Test
public void test() {
      FooDto[] foos = RestAssured.get("/foos").as(FooDto[].class);
      assertThat(foos.length, is(2));
      }

@Test
public void test() {
    RestAssured.get("/foos").then().assertThat()
      .length(2);
}

### Ans.
@Test
public void test() {
    RestAssured.get("/foos").then().assertThat()
      .body("size()", is(2));
}

### Q. In REST Assured, how can I check if a field is present or not in the response?
       How can I make sure that my response, let's say it is in JSON, either contains or does not contain a specific 
     field?

when()
    .get("/person/12345")
.then()
    .body("surname", isPresent()) // Doesn't work...
    .body("age", isNotPresent()); // ...But that's the idea.
I'm looking for a way to assert whether my JSON will contain or not the fields age and surname.

### Ans.
You can use the Hamcrest matcher hasKey() on JSON strings as well.

`when()`
    `.get("/person/12345")`
`.then()`
    `.body("$", hasKey("surname"))`
    `.body("$", not(hasKey("age")));`

