this image is to make a retnal that its method is FromCompany

![image](https://github.com/user-attachments/assets/24d55f9d-1b14-4123-8841-2a25df4d71aa)

this image is to choose a car

![image](https://github.com/user-attachments/assets/3080abbf-6db8-4d04-956d-b374942dd54f)

this is to selcet a user

![image](https://github.com/user-attachments/assets/10fcd93c-eb81-4500-be82-7b02c77e1efc)

this is the enterd data

![image](https://github.com/user-attachments/assets/97cdef1e-9ab8-43c1-b746-f723ac489b96)


this is data base before 

![image](https://github.com/user-attachments/assets/ce8f74e5-cefc-4ae6-bd3d-50fe5eb6db3e)


and this is after

![image](https://github.com/user-attachments/assets/06b484c4-df3c-49ef-aa40-8436dfa5e582)


this is the request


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




