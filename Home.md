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
`I have an endpoint that returns a JSON like:`

`[`
  `{"id" : 4, "name" : "Name4"},`
  `{"id" : 5, "name" : "Name5"}`
`]`
`and a DTO class:`

`public class FooDto {`
    `public int id;`
    `public String name;`
`}`
`Now, I'm testing the length of the returned json array this way:`

`@Test`
`public void test() {`
    `FooDto[] foos = RestAssured.get("/foos").as(FooDto[].class);`
    `assertThat(foos.length, is(2));`
`}`
`But, is there any way to do it without cast to FooDto array? Something like this:`

`@Test`
`public void test() {`
    `RestAssured.get("/foos").then().assertThat()`
      `.length(2);`
`}`

### Ans.
@Test
`public void test() {`
    `RestAssured.get("/foos").then().assertThat()`
      `.body("size()", is(2));`
`}`