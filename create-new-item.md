this is the page for creating a new car

![image](https://github.com/user-attachments/assets/e11b2aa0-cd64-468f-9b47-8b13d9e1817a)


these are the filled data

![image](https://github.com/user-attachments/assets/5511f692-211f-4dc3-b49b-ba196eae22fb)


these before adding the new item

![image](https://github.com/user-attachments/assets/884b3a19-d959-42a2-901d-736baf7c1ab1)


this is after adding the item

![image](https://github.com/user-attachments/assets/5403c4d7-8362-42d7-902b-d4ed4c54a6b9)


and this is the request


Future<void> createCar(
    String name, String model, String rentPrice, String imagePath) async {
  final String url = 'http://localhost:4000/api/cars/create';

  final headers = {
    'Authorization': 'Bearer $token',
    'Content-Type': 'application/json',
  };

  final body = jsonEncode({
    'UserId': userid,
    'Name': name,
    'Model': model,
    'RentPrice': rentPrice,
    'availability': true,
    'Image': imagePath,
  });

  final response = await http.post(
    Uri.parse(url),
    headers: headers,
    body: body,
  );

  if (response.statusCode == 201) {
 
  } else {
    throw Exception('Failed to create car: ${response.reasonPhrase}');
  }
}



