this page is to add a near location for pickup method:

![image](https://github.com/user-attachments/assets/f8c02936-7ce7-4320-86ea-b0bac0df7ac8)


![image](https://github.com/user-attachments/assets/72fb83de-9b2f-4828-82e4-1cad80039061)

this image before adding data to the data base:

![image](https://github.com/user-attachments/assets/1cb902cb-8dd2-4183-baae-991c1bce16a2)


and this image after adding the location 

![image](https://github.com/user-attachments/assets/d4403ff6-e590-4358-9580-bec8f8b1af07)

and this is the request:

Future<void> createLocation(double latitude, double longitude) async {
  final url = Uri.parse(
      'http://localhost:4000/api/admin/locations'); 

  final headers = {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer $token', 
  };

  final body = jsonEncode({
    'latitude': latitude,
    'longitude': longitude,
  });

  try {
    final response = await http.post(url, headers: headers, body: body);
    if (response.statusCode == 201) {
      final data = jsonDecode(response.body);
    }
  } catch (e) {}
}
