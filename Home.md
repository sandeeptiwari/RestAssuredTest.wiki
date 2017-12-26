Welcome to the RestAssuredTest wiki!

### Q. REST Assured - Generic List deserialization?
Ans. Person[] persons = given().when().get("person/").as(Person[].class);
