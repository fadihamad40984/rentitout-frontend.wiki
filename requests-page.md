this is the page of the requests

![image](https://github.com/user-attachments/assets/11981423-e6f9-49a8-b5d5-3844ef413dad)


these are requests in data base i will approve the first and reject the second request

![image](https://github.com/user-attachments/assets/a5380dbb-4563-4235-bac2-1d6d1a86f834)

![image](https://github.com/user-attachments/assets/ed9971a7-ed9f-4bd3-a045-6a93b0f6c4a0)

![image](https://github.com/user-attachments/assets/4f6ebbdb-224d-4cff-b072-4679d29d4cf3)


this image to show that the requests have a new status then they will not appear

![image](https://github.com/user-attachments/assets/2538f9ac-471e-4756-9d1e-64feccf45b14)

and they will appear in the renter requests page as:

![image](https://github.com/user-attachments/assets/89a447f2-2dbc-4a01-8585-1cb9dccbbd80)


and these are the requests

Future<void> _approachRequest(RentRequest2 request) async {
   
 final url = Uri.parse("http://localhost:4000/api/rentals/status");

  try {
    final response = await http.patch(
      url,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token',
      },
      body: json.encode({
        'id': request.id,
       'status': 'approved',
      }),
    );

    if (response.statusCode == 200) {
    

    }
  } catch (error) {}
  }

  Future<void> _rejectRequest(RentRequest2 request) async {
  final url = Uri.parse("http://localhost:4000/api/rentals/status");

  try {
    final response = await http.patch(
      url,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token',
      },
      body: json.encode({
        'id': request.id,
       'status': 'rejected',
      }),
    );

    if (response.statusCode == 200) {
    

    }
  } catch (error) {}
  }

