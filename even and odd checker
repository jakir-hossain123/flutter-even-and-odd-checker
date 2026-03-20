
import 'package:flutter/material.dart';

void main (){
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: HomePage(),
    );
  }
}


class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  TextEditingController numberController = TextEditingController();
  String numberType ='';

  @override
  void dispose(){
    numberController.dispose();
    super.dispose();


  }
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.deepOrange[400],
      body: Center(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 20.0),
          child: Column(mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(numberType,style: TextStyle(fontSize: 30,color:Colors.black),),
              const SizedBox(height: 30,),
              TextField(

                keyboardType: TextInputType.number,
                controller: numberController,
                decoration: InputDecoration(
                  suffixIcon: IconButton(onPressed: (){
                    setState(() {
                      numberController.clear();
                    });
                  }, icon: Icon(Icons.clear)),
                  hintText: 'Enter Number',
                  border: OutlineInputBorder(
                    borderSide: BorderSide(width: 2,color: Colors.black)
                  )
                ),
              ),
              const SizedBox(height: 20,),
              ElevatedButton(onPressed: () {
                setState(() {
                  if(int.parse(numberController.text)% 2== 0){
                    numberType = 'Even';
                  }
                  else{
                    numberType ='Odd';
                  }
                });
              }, child: Text('Enter Number'))
            ],
          ),
        ),
      ),
    );
  }
}
