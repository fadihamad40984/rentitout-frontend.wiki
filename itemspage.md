this page is to get all cars and updating or deleting it

![image](https://github.com/user-attachments/assets/205c7a46-44a0-4fc0-a562-edc5cb7350cb)

i will choose the second car and i will change its inf

these data before updating it

![image](https://github.com/user-attachments/assets/5c454a39-4a62-46fc-bb2a-c3b9b5116eef)

![image](https://github.com/user-attachments/assets/ec2b7bf8-e869-494f-80eb-3a11062c6077)
 
these are the entered new data

![image](https://github.com/user-attachments/assets/16fe22a2-a482-4735-988a-7d12fb406629)

![image](https://github.com/user-attachments/assets/c98a2cb2-46f6-4302-bc20-8318be49a4c3)


this request is for updating a car



Future<void> updatecar(int id, String name, String model, String price) async {
  final url = Uri.parse("http://localhost:4000/api/cars/$id");

  try {
    final response = await http.put(
      url,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token', 
      },
      body: jsonEncode({
        'Name': name,
        'Model': model,
        'RentPrice': price,
      }),
    );

    if (response.statusCode == 200) {
      print("Car updated successfully");
    } else {
      print("Failed to update car: ${response.statusCode}");
    }
  } catch (error) {
    print("Error: $error");
  }
}



now i want to delete the second car

![image](https://github.com/user-attachments/assets/30f77c5d-dd19-47df-a9db-35d21eb40809)


![image](https://github.com/user-attachments/assets/0a6bff7f-5120-455f-bc8b-18f31dae9eb0)


![image](https://github.com/user-attachments/assets/f5ce237c-09d7-43e2-b83b-82e2e03ac875)


Future<void> deletecar(int id) async {
  final url = Uri.parse("http://localhost:4000/api/cars/$id");

  try {
    final response = await http.delete(
      url,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token', 
      },
    );

    if (response.statusCode == 200) {
      print("deleted");
    }
  } catch (error) {}
}

Future<void> updatecar(int id, String name, String model, String price) async {
  final url = Uri.parse("http://localhost:4000/api/cars/$id");

  try {
    final response = await http.put(
      url,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token', 
      },
      body: jsonEncode({
        'Name': name,
        'Model': model,
        'RentPrice': price,
      }),
    );

    if (response.statusCode == 200) {
      print("Car updated successfully");
    } else {
      print("Failed to update car: ${response.statusCode}");
    }
  } catch (error) {
    print("Error: $error");
  }
}
