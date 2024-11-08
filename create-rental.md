this image shows the available cars to rent :

![image](https://github.com/user-attachments/assets/cfbd5381-da7b-4a76-840c-af6db3f1ac5f)

and this is the cars in the data base

![image](https://github.com/user-attachments/assets/216d0269-94e8-439b-be47-560489ba0970)

and when i click at the car then this page will be opened 👍 

![image](https://github.com/user-attachments/assets/fc4840b8-1822-4987-9d6c-19301e7287e2)

this image shows the methods that can be used 

![image](https://github.com/user-attachments/assets/181fdef1-40f0-482b-bdda-9d4469c9dead)

these data are entered :

![image](https://github.com/user-attachments/assets/c3c3db7c-67e1-45a7-a32d-d250cffdbbab)

this data after renting it 

![image](https://github.com/user-attachments/assets/d429d7fa-b472-4ec4-baa6-da3c94dd4d5e)

here are the requests


Future<void> fetchCars() async {
  final String url = 'http://localhost:4000/api/cars';
  final headers = {
    'Authorization': 'Bearer $token',
    'Content-Type': 'application/json',
  };

  try {
    final response = await http.get(Uri.parse(url), headers: headers);
    cars=[];
    items = [];
    if (response.statusCode == 200) {
      List<dynamic> jsonResponse = jsonDecode(response.body);

      for (int i = 0; i < jsonResponse.length; i++) {
        if (jsonResponse[i]['availability'].toString() == '1') {
          cars.add({
            'id': jsonResponse[i]['id'].toString(),
            'name': jsonResponse[i]['Name'],
            'model': jsonResponse[i]['Model'],
            'pricePerDay': jsonResponse[i]['RentPrice'],
            'imageUrl': jsonResponse[i]['Image'],
            'availability': jsonResponse[i]['availability'].toString()
          });
        }
        print(cars);
        items.add(Item(
            id: jsonResponse[i]['id'],
            name: jsonResponse[i]['Name'],
            description: jsonResponse[i]['Model'],
            price: double.parse(jsonResponse[i]['RentPrice']),
            imageUrl: jsonResponse[i]['Image']));
      }
    } else {
      throw Exception('Failed to load cars');
    }
  } catch (error) {
    throw Exception('Error occurred while fetching cars');
  }
}


Future<void> createRental({
  required String carId,
  required String renterId,
  required String startDate,
  required int rentalDuration,
  required String rentalMethod,
}) async {
  final String url = 'http://localhost:4000/api/rentals';

  final headers = {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer $token',
  };
  DateTime start = DateTime.parse(startDate);
  DateTime end = start.add(Duration(days: rentalDuration));
  String endDate = end.toIso8601String();
  final body = jsonEncode({
    'Car-Id': carId,
    'renter_id': renterId,
    'start_date': startDate,
    'end_date': endDate,
    'rental_duration': rentalDuration,
    'rental_method': rentalMethod,
  });

  try {
    final response = await http.post(
      Uri.parse(url),
      headers: headers,
      body: body,
    );
    if (response.statusCode == 201) {
      final responseData = jsonDecode(response.body);
    }
  } catch (e) {}
}







