import streamlit as st
import pandas as pd
import numpy as np
import math
def entropy ( col ) :
values , counts = np . unique ( col , r e t u r n _ c o u n t s = True )
return - sum (( c / len ( col ) ) * math . log2 ( c / len ( col ) ) for c in counts )
def info_gain ( df , attr , target ) :
t o t a l _ e n t r o p y = entropy ( df [ target ])
vals = df [ attr ]. unique ()
w e i g h t e d _ e n t r o p y = sum (( len ( df [ df [ attr ] == v ]) / len ( df ) ) * entropy ( df [ df
[ attr ] == v ][ target ]) for v in vals )
return t o t a l _ e n t r o p y - w e i g h t e d _ e n t r o p y
def id3 ( df , target , attrs ) :
if len ( df [ target ]. unique () ) == 1: return df [ target ]. iloc [0]
if not attrs : return df [ target ]. mode () [0]
best = max ( attrs , key = lambda a : info_gain ( df , a , target ) )
tree = { best : {}}
for val in df [ best ]. unique () :
sub_df = df [ df [ best ] == val ]
tree [ best ][ val ] = id3 ( sub_df , target , [ a for a in attrs if a != best
])
return tree
def predict ( tree , in pu t_d at a ) :
if not i si ns ta nc e ( tree , dict ) : return tree
root = next ( iter ( tree ) )
val = in pu t_d at a . get ( root )
if val in tree [ root ]: return predict ( tree [ root ][ val ] , inp ut _d at a )
return " Unknown "
st . title ( " ID3 Decision Tree Cla ss if ie r " )
data_dict = {
" outlook " : [ ’ sunny ’
,
’ sunny ’
,
’ overcast ’
,
’ rain ’
,
’ rain ’
,
’ overcast ’
,
’
sunny ’
,
’ sunny ’
,
’ overcast ’
,
’ rain ’
,
’ overcast ’
,
’ overcast ’
,
’ rain ’
,
’
sunny ’] ,
" humidity " : [ ’ high ’
,
’ normal ’
,
’ high ’
,
’ normal ’
,
’ high ’
,
’ high ’
,
’ normal ’
,
’ normal ’
,
’ normal ’
,
’ normal ’
,
’ normal ’
,
’ high ’
,
’ high ’
,
’ normal ’] ,
" pl ay te nn is " : [ ’ no ’
,
’ yes ’
,
’ yes ’
,
’ yes ’
,
’ no ’
,
’ yes ’
,
’ yes ’
,
’ yes ’
,
’ no ’
,
’ yes ’
,
’ no ’
,
’ yes ’
,
’ yes ’
,
’ yes ’]
}
df = pd . DataFrame ( data_dict )
u p l o a d e d _ f i l e = st . f i l e _ u p l o a d e r ( " Upload CSV "
, type = " csv " )
if u p l o a d e d _ f i l e : df = pd . read_csv ( u p l o a d e d _ f i l e )
ta rg et _c ol = st . selectbox ( " Target Column " , df . columns , index = len ( df . columns )
-1)
features = [ c for c in df . columns if c != t ar get _c ol ]
if st . button ( " Train " ) :
tree = id3 ( df , target_col , features )
st . s e s s i o n _ s t a t e [ ’ tree ’] = tree
st . json ( tree )
if ’ tree ’ in st . s e s s i o n _ s t a t e :
inputs = { col : st . selectbox ( col , df [ col ]. unique () ) for col in features }
2
if st . button ( " Predict " ) :
st . write ( f " Result : { predict ( st . s e s s i o n _ s t a t e [ ’ tree ’] , inputs ) } " )
