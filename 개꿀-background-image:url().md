> `<style>
.divcover {
    width:300px; height:300px; overflow: hidden;
}

.cover{
    display: block;
    /* width: 100%; */
    /* height: 170px; */
    background-size: cover;
    background-position: 50% 50%;
    background-color: #ddd;
    
    margin: 0 auto;

}
</style>

<%String a = "images/api23.jpg";
String b = "images/api30.jpg";%>
    <span class="divcover cover" style="background-image:url('<%=a%>');"> 
        
    </span>

`