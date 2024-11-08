this is the first page that shows info for the new user:

![image](https://github.com/user-attachments/assets/9e74d698-8027-4d82-a059-2ac8012305c7)

this is the second image the shows the other info and the role for the new user 

![image](https://github.com/user-attachments/assets/c9817878-4a75-4558-a798-aa552584d14d)

and i choosed user , then this image for the dialog to get the verification code at the entered email

![image](https://github.com/user-attachments/assets/c737a08b-1f4c-4fac-97d0-a882e6a5a272)

this image shows that the email is received to enter it :

![image](https://github.com/user-attachments/assets/5b8a0060-f25a-4600-b042-62205c912277)

and the folowing image shows the code at the input

![image](https://github.com/user-attachments/assets/02950e5c-c6bc-4dfe-94e6-d79a7a67db25)

and this image is to show that the email is verified

![image](https://github.com/user-attachments/assets/223d3485-73a2-4865-bc82-7bc18890a2a5)

![image](https://github.com/user-attachments/assets/4f95bfed-b070-47d2-99aa-dda8395f26c8)


and this is the code for register :

final Map<String, dynamic> requestData = {
    'email': email,
    'password': passwordController.text,
    'phone_number': phoneController.text,
    'first_name': firstNameController.text,
    'last_name': lastNameController.text,
    'role': _selectedRole,
  };


  final String jsonRequest = jsonEncode(requestData);

  try {
    
   final response = await http.post(
          Uri.parse('http://localhost:4000/api/users/register'), 
          headers: {
            'Content-Type': 'application/json',
          },
          body: jsonRequest,
        );

    if (response.statusCode == 200) {
     
      print('Registration successful: ${response.body}');
      emailConfirmed = true;
    } else {
      
      print('Error: ${response.statusCode} - ${response.body}');
    }
  } catch (e) {
   
    print('Network error: $e');
  }
}

and this is for verify the email:

   final Map<String, dynamic> requestData = {
        'email': emailController.text,
        'verification_code': verificationCodeController.text
       
      };

      final String jsonRequest = jsonEncode(requestData);

      try {
final response = await http.post(
          Uri.parse(
              'http://localhost:4000/api/users/verify-email'), 
          headers: {
            'Content-Type': 'application/json',
          },
          body: jsonRequest,
        );

        if (response.statusCode == 200) {
          
          emailConfirmed = true;
          Navigator.push(
            context,
            MaterialPageRoute(
              builder: (context) => LoginPage(),
            ),
          );

        } else {

         print(response.body);
        }
      } catch (e) {

        print('Network error: $e');
      }




