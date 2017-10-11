Dans notre cas, nous travaillons sur une humeur, échelle unique qui en première approche, cela correspondrait au "bonheur". On peut renseigner dans la "value" correspondant à cette humeur. https://www.w3.org/TR/emotionml/#s4.4


<emotionml version="1.0" xmlns="http://www.w3.org/2009/10/emotionml">
   
    <!-- Vocabulary definitions -->
   
    <vocabulary type="category" id="big6">
        <item name="anger"/>
		<!-- colère -->
        <item name="disgust"/>
		<!-- dégout -->
        <item name="fear"/>
		<!-- peur -->
        <item name="happiness"/>
		<!-- bonheur -->
        <item name="sadness"/>
		<!-- tristesse -->
        <item name="surprise"/>
		<!-- suprise -->
    </vocabulary>

    <vocabulary type="dimension" id="fsre-dimensions">
        <item name="valence"/>
		<!-- valence -->
        <item name="potency"/>
		<!-- puissance -->
        <item name="arousal"/> 
		<!-- éveil -->
        <item name="unpredictability"/>
		<!-- pas prédictible -->
    </vocabulary>

    <vocabulary type="action-tendency" id="frijda-subset">
        <item name="approach"/>
        <item name="avoidance"/>
        <item name="rejecting"/>
    </vocabulary>

    <!-- Emotion elements -->
   
    <emotion category-set="#big6" action-tendency-set="#frijda-subset">
        <category name="fear"/>
        <action-tendency name="approach" value="0.0"/>
        <action-tendency name="avoidance" value="0.9"/>
    </emotion>

    <emotion dimension-set="#fsre-dimensions">
        <dimension name="arousal" value="0.3"/>
    </emotion>

</emotionml>