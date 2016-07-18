General Menu:

    var GUI;
      var menu;
      var exitUI;
      function dip2px(dips){
      var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
      return Math.ceil(dips * ctx.getResources().getDisplayMetrics().density);
      }
      function newLevel(){
      var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
      ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
      try{
      var layout = new android.widget.LinearLayout(ctx);
      layout.setOrientation(1);
      var menuBtn = new android.widget.Button(ctx);
      menuBtn.setText('Menu');
      menuBtn.setOnClickListener(new android.view.View.OnClickListener({
      onClick: function(viewarg){
      mainMenu();
      exit();
      }
      }));
      layout.addView(menuBtn);
      GUI = new android.widget.PopupWindow(layout, android.widget.RelativeLayout.LayoutParams.WRAP_CONTENT, android.widget.RelativeLayout.LayoutParams.WRAP_CONTENT);
      GUI.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.TRANSPARENT));
      GUI.showAtLocation(ctx.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.BOTTOM, 10, 20);
      }catch(err){
      print('An error occured: ' + err);
      }
      }}));
      }
       function mainMenu(){
      var ctx = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
      ctx.runOnUiThread(new java.lang.Runnable({ run: function(){
      try{
      var menuLayout = new android.widget.LinearLayout(ctx);
      var menuScroll = new android.widget.ScrollView(ctx);
      var menuLayout1 = new android.widget.LinearLayout(ctx);
      menuLayout.setOrientation(1);
      menuLayout1.setOrientation(1);
      menuScroll.addView(menuLayout);
      menuLayout1.addView(menuScroll);
      var button = new android.widget.Button(ctx);
      button.setText('Button');
      button.setOnClickListener(new android.view.View.OnClickListener({
      onClick: function(viewarg){
      //Your Code Here...
      }
      }));
      menuLayout.addView(button);
      //More buttons...
      menu = new android.widget.PopupWindow(menuLayout1, ctx.getWindowManager().getDefaultDisplay().getWidth()/2, ctx.getWindowManager().getDefaultDisplay().getHeight());
      menu.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.BLACK));
      menu.showAtLocation(ctx.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.TOP, 0, 0);
      }catch(error){
      print('An error occured: ' + error);
      }
      }}));
      }
      function exit(){
      var ctxe = com.mojang.minecraftpe.MainActivity.currentMainActivity.get();
      ctxe.runOnUiThread(new java.lang.Runnable({ run: function(){
      try{
      var xLayout = new android.widget.LinearLayout(ctxe);
      var xButton = new android.widget.Button(ctxe);
      xButton.setText('X');
      xButton.setTextColor(android.graphics.Color.WHITE);
      xButton.setOnClickListener(new android.view.View.OnClickListener({
      onClick: function(viewarg){
      exitUI.dismiss();
      menu.dismiss();
      }
      }));
      xLayout.addView(xButton);
      exitUI = new android.widget.PopupWindow(xLayout, dip2px(40), dip2px(40));
      exitUI.setBackgroundDrawable(new android.graphics.drawable.ColorDrawable(android.graphics.Color.TRANSPARENT));
      exitUI.showAtLocation(ctxe.getWindow().getDecorView(), android.view.Gravity.RIGHT | android.view.Gravity.TOP, 0, 0);
      }catch(exception){
      print(exception);
      }
      }}));
      }

CheckBox:

    var checked = false;
      var button = new android.widget.CheckBox(ctx);
      button.setText('Button');
      button.setChecked(checked);
      button.setOnClickListener(new android.view.View.OnClickListener({
      onClick: function(viewarg){
      if(!checked){
      checked = true;
      //Your Code Here...
      }else{
      checked = false;
      //Your Code Here...
      }
      button.setChecked(checked);
      }
      }));
      menuLayout.addView(button);

TextView:

    var textview = new android.widget.TextView(ctx);
      textview.setTextSize(25);
      textview.setText('I`m TextView!');
      textview.setGravity(android.view.Gravity.CENTER);
      menuLayout.addView(textview);

Toggle:

    var toggled = false;
      var button = new android.widget.ToggleButton(ctx);
      button.setText('Button');
      button.setChecked(toggled);
      button.setOnClickListener(new android.view.View.OnClickListener({
      onClick: function(viewarg){
      if(!toggled){
      toggled = true;
      //Your Code Here...
      }else{
      toggled = false;
      //Your Code Here...
      }
      button.setChecked(toggled);
      }
      }));
      menuLayout.addView(button);

Switch:

    var switched = false;
      var button = new android.widget.Switch(ctx);
      button.setText('Button');
      button.setChecked(switched);
      button.setOnCheckedChangeListener(new android.widget.CompoundButton.OnCheckedChangeListener({
      onCheckedChanged: function(){
      if(!switched){
      switched = true;
      //Your Code Here...
      }else{
      switched = false;
      //Your Code Here...
      }
      button.setChecked(switched);
      }
      }));
      menuLayout.addView(button);

SeekBar:

    var sbpProgress = 0;
      var sbp = new android.widget.SeekBar(ctx);
      sbp.setMax(3);
      sbp.setProgress(sbpProgress);
      sbp.setOnSeekBarChangeListener(new android.widget.SeekBar.OnSeekBarChangeListener()
      {
      onStopTrackingTouch: function(view)
      {
      sbpProgress=sbp.getProgress();
      if(sbpProgress==0)
      {
      //Your Code Here...(0/3)
      }
      if(sbpProgress==1)
      {
      //Your Code Here...(1/3)
      }
      if(sbpProgress==2)
      {
      //Your Code Here...(2/3)
      }
      if(sbpProgress==3)
      {
      //Your Code Here...(3/3)
      }
      }
      });
      menuLayout.addView(sbp);