this page is for requests:

![image](https://github.com/user-attachments/assets/7cf67254-b8ec-4f10-956a-eb5dde6e1d15)

![image](https://github.com/user-attachments/assets/63e96792-2f6e-4214-aafc-353d043549dc)

Future<void> getRentalsByUser() async {
  getProfile();

  final url = Uri.parse("http://localhost:4000/api/rentals/user/$userid");

  try {
    final response = await http.get(
      url,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token', 
      },
    );

    if (response.statusCode == 200) {
      requests.clear();
      List<dynamic> rentals = jsonDecode(response.body);

      for (int i = 0; i < rentals.length; i++) {
        String carname = "";
        String carmodel = "";
        String carimage = "";
        for (int j = 0; j < cars.length; j++) {
          if (cars[j]['id'].toString() == rentals[i]['Car_Id'].toString()) {
            carname = cars[j]['name']!;
            carmodel = cars[j]['model']!;
            carimage = cars[j]['imageUrl']!;
            break;
          }
        }

        requests.add(
          RentRequest(
            carName: carname,
            carModel: carmodel,
            imageUrl: carimage,
            status: rentals[i]['rental_status'],
          ),
        );
      }
    }
  } catch (error) {}
}
