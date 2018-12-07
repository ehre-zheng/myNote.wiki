    // 签名美化抠图的处理 signImg规定要使用图像、画布或视频
    function dealImg(signImg,w,h){
      var context= canvas.getContext("2d");
      context.font = "20px Georgia";
      context.textAlign = 'center'; //文本水平对齐方式
      context.textBaseline = 'bottom'; //文本垂直方向，基线位置
      var imgData = context.getImageData(0, 0, canvas.width, canvas.height).data;
      var lOffset = canvas.width, rOffset = 0,tOffset = canvas.height, bOffset = 0;
      // 扫描整个画布上的元素
      for (var i = 0; i < canvas.width; i++) {
          for (var j = 0; j < canvas.height; j++) {
              var pos = (i + canvas.width * j) * 4
              if (imgData[pos] == 255 || imgData[pos + 1] == 255 || imgData[pos + 2] == 255 || imgData[pos + 3] == 255) {
                  bOffset = Math.max(j, bOffset); // 找到有色彩的最下端
                  rOffset = Math.max(i, rOffset); // 找到有色彩的最右端

                  tOffset = Math.min(j, tOffset); // 找到有色彩的最上端
                  lOffset = Math.min(i, lOffset); // 找到有色彩的最左端
              }
          }
      }
      lOffset++;
      rOffset++;
      tOffset++;
      bOffset++;

    var c = document.createElement("canvas");
    if(w&&h){ // 如果签名设置了生产的固定宽高，则将签名处理放在固定宽高画布的中间
        // 将画布设置为指定宽高
        c.width = w;
        c.height = h;
        // 计算出签字所占的宽高
        var width = rOffset-lOffset;
        var height = bOffset-tOffset;

         // 取合适的缩放比例
        var zoom = Math.min(w/width,h/height) 
        // 调整缩放比例为原比例的0.8倍，预留画布空白空间
        var dw = zoom*width*0.8; 
        var dh = zoom*height*0.8;

        var ctx = c.getContext("2d");
        ctx.font = "20px Georgia";

        ctx.drawImage(signImg, lOffset, tOffset, width, height,  (w-dw)/2, (h-dh)/2, dw,dh);
    } else { // 否则纯粹的抠图签名
      c.width = rOffset-lOffset;
      c.height = bOffset-tOffset;
      var ctx = c.getContext("2d");
      ctx.font = "20px Georgia";
      ctx.drawImage(signImg, lOffset, tOffset, c.width, c.height,  0, 0, c.width,c.height);
    }
      return c
    }