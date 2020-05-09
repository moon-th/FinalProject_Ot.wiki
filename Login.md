`  @RequestMapping(value="login.do",method=RequestMethod.POST)
	  public void login(String id, String pwd, HttpServletResponse response,HttpSession session) throws IOException{

	  String msg = "";
          //ajax를 이용하여 리스폰스로 응답
	  PrintWriter out = response.getWriter();
	  Member m = mService.loginMember(id, pwd);	  
	  //로그인한 회원이 해당 쿠폰을 가지고 있는지의 여부확인
	  int cpCount1 = mService.cpCount1(m);	
	  int cpCount2 = mService.cpCount2(m);	
	  int cpCount3 = mService.cpCount3(m);	
	  int cpCount4 = mService.cpCount4(m);	
	  
	  CouponMem com = new CouponMem();
	  com.setMemno(m.getMemNo());
	                         // 사용 금액별로 등급쿠폰 발행 
				 if(m.getMemSumMoney() >= 100000  && cpCount1 == 0) {
					 com.setCpno(2); 
						int result = mService.insertRateCp(com);  
				 }else if(m.getMemSumMoney() >= 300000 && cpCount2 ==0) {
					 com.setCpno(3); 
						int result = mService.insertRateCp(com);  
				 }else if(m.getMemSumMoney() >= 500000 && cpCount3==0) {
					 com.setCpno(4); 
						int result = mService.insertRateCp(com);  
				 }else if(m.getMemSumMoney() >= 700000 && cpCount4==0) {
					 com.setCpno(5); 
						int result = mService.insertRateCp(com);  
				 }
	
	         //암호화후 저장된 비밀번호를 입력한 비밀번호와 매칭시켜 확인
		if (m != null  && bcryptPasswordEncoder.matches(pwd, m.getMemPwd() )) {
			
			  msg = "ok";
			  session.setAttribute("loginMember", m);
		  }else {
			  msg="fail";
		  }
		  out.print(msg);
	  }`