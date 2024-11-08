this is the data base before making a review:

![image](https://github.com/user-attachments/assets/670b03cc-0d61-42b5-b4e8-609307817891)


this image is for making a review

![image](https://github.com/user-attachments/assets/609e8faf-d97a-422d-820d-bf999fcecaec)


![image](https://github.com/user-attachments/assets/7a9a5984-2001-4b85-b226-8a52242c81eb)


Future<void> submitReview(String comment, int rating) async {
  const String url = 'http://localhost:4000/api/rentals/reviews';
  
  

  
  try {
    
    if (rating < 1 || rating > 5) {
      print('Rating must be between 1 and 5.');
      return;
    }
    
    
    final Map<String, dynamic> requestBody = {
      'rating': rating,
      'comment': comment,
    };
    
    
    final response = await http.post(
      Uri.parse(url),
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer $token', 
      },
      body: jsonEncode(requestBody),
    );

    
    if (response.statusCode == 201) {
      print('Review submitted successfully');
      print('Review ID: ${jsonDecode(response.body)['review_id']}');
    } else if (response.statusCode == 403) {
      print('You are not authorized to submit a review.');
    } else {
      print('Failed to submit review: ${jsonDecode(response.body)['message']}');
    }
  } catch (error) {
    print('Error submitting review: $error');
  }
}

}