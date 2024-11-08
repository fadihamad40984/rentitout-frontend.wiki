this is image is to show a chart for the ratings:

![image](https://github.com/user-attachments/assets/9340b214-a318-439c-aa36-a1a6b62e1ce9)

and this to show the texts of reviews

![image](https://github.com/user-attachments/assets/dd2e0c85-e1c9-46ed-85d8-76af5566eb94)

and this is the data-base :

![image](https://github.com/user-attachments/assets/930818c4-3bce-4c0d-af2d-1803934a51ef)
 
and this is the requests:
Future<void> fetchReviews() async {
  final String url =
      'http://localhost:4000/api/admin/reviews'; 

  final headers = {
    'Authorization':
        'Bearer $token', 
    'Content-Type': 'application/json', 
  };

  final response = await http.get(Uri.parse(url), headers: headers);

  if (response.statusCode == 200) {
    List<dynamic> jsonResponse = jsonDecode(response.body);
    for (int i = 0; i < jsonResponse.length; i++) {
      final review = jsonResponse[i];
      numbers.add(review['rating']);

      reviews.add(
        review['comment'],
      );
    }
  } else {
    throw Exception('Failed to load reviews: ${response.reasonPhrase}');
  }
}


