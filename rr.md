```
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:flutter/material.dart';
import 'package:get/get.dart';

import '../model/profile.dart';

class AuthController extends GetxController{
  var idcontroller = TextEditingController(); //id받기
  var pwController = TextEditingController(); //pw받기
  final Rxn<User> user = Rxn<User>(); //Auth에서 만들어주는 User
  final Rxn<Profile> profile = Rxn<Profile>();  //정보변경 위함
  fetchProfile(String uId) async{   //개개인의 uId로 정보 변경
   var res = await FirebaseFirestore.instance.collection('profile').doc(uId).get();
   print(res.data());
   var data = res.data()!;
   
   
   profile(Profile(culture: data['culture'], job: data['job'], age: data['age']));  //원하는 정보로 변경
  }
  
  @override //유저상태 업데이트 되는 지 캐칭
  onInit(){
    super.onInit();
    //유저상태 바뀌면 뭐할건지
    FirebaseAuth.instance.userChanges().listen((value) { 
     //유저 값 갱신
     user(value);
      if(value != null){  
        fetchProfile(value.uid);
        Get.toNamed("/main");
      }else { //유저가 없는 상태, login으로 가
        Get.toNamed("/login"); 
      }
    });
  }
  
   handleLoginButton() async{
     var res = await FirebaseAuth.instance.signInWithEmailAndPassword( //이메일 비밀번호로 로그인
        email: idcontroller.text, password: pwController.text);
  }

  
}
```
