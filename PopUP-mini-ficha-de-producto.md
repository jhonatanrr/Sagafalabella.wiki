
<style>
.conetenedot-prueba{ width:958px; height:400px}


.popup {    width:100%;   height:100%;    display:none;    position:fixed;    top:0px;    left:0px;    background:rgba(0,0,0,0.5);}
.popup-inner {  max-width:700px;   width:90%;  padding:40px; position:absolute;  top:50%;  left:50%;  -webkit-transform:translate(-50%, -50%);   transform:translate(-50%, -50%);   box-shadow:0px 2px 6px rgba(0,0,0,1);   border-radius:3px;   background:#fff;}
.popup-close {  width:30px; height:30px;  padding-top:4px;  display:inline-block;  position:absolute;   top:0px; right:0px;  transition:ease 0.25s all;  -webkit-transform:translate(50%, -50%);  transform:translate(50%, -50%);  border-radius:1000px;  background:rgba(0,0,0,0.8);  font-family:Arial, Sans-Serif; font-size:20px; text-align:center;  line-height:100%;  color:#fff;}
.popup-close:hover {  -webkit-transform:translate(50%, -50%) rotate(180deg);  transform:translate(50%, -50%) rotate(180deg);   background:rgba(0,0,0,1);  text-decoration:none;}
.btn{     background: #ccc; padding: 10px;  margin-top: 30px;  float: left; margin-left: 30px;}
</style>






<script>
    
  
    
$(function() {

    $('[data-popup-open]').on('click', function(e)  {
        var targeted_popup_class = jQuery(this).attr('data-popup-open');
        $('[data-popup="' + targeted_popup_class + '"]').fadeIn(350);

        e.preventDefault();
    });
 
    
    $('[data-popup-close]').on('click', function(e)  {
        var targeted_popup_class = jQuery(this).attr('data-popup-close');
        $('[data-popup="' + targeted_popup_class + '"]').fadeOut(350);
 
        e.preventDefault();
    });
});
    
  setInterval(function(){ if($('.despmenu #contenedorElastico').eq(1).is(':visible')){$('.popup').hide()} }, 100);
        
</script>





<div class="conetenedot-prueba">
<a class="btn" data-popup-open="popup-1" href="#">VER PRODUCTO 1</a>
<a class="btn" data-popup-open="popup-2" href="#">VER PRODUCTO 2</a>
<a class="btn" data-popup-open="popup-3" href="#">VER PRODUCTO 3</a>
</div> 
 
 
 
 
<div class="popup" data-popup="popup-1">
    <div class="popup-inner">
        <iframe id="iframeID" src="/falabella-pe/browse/popup/miniProduct.jsp?productId=880441662&amp;pageFrom=miniPDP" width="700" height="490"></iframe>
        <a class="popup-close" data-popup-close="popup-1" href="#">x</a>
    </div>
</div>


<div class="popup" data-popup="popup-2">
    <div class="popup-inner">
        <iframe src="/falabella-pe/browse/popup/miniProduct.jsp?productId=880456792&color=Coral&isColorGroupFacet=true&pageFrom=miniPDP" width="700" height="490"></iframe>
        <a class="popup-close" data-popup-close="popup-2" href="#">x</a>
    </div>
</div>

<div class="popup" data-popup="popup-3">
    <div class="popup-inner">
        <iframe src="/falabella-pe/browse/popup/miniProduct.jsp?productId=14536352&color=Verde&isColorGroupFacet=true&pageFrom=miniPDP" width="700" height="490"></iframe>
        <a class="popup-close" data-popup-close="popup-3" href="#">x</a>
    </div>
</div>














