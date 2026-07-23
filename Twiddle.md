
Twiddle

Commodore C-128 open source game as published in the 1987-Feb issue of run magazine for hobbiests to type in and play.  https://archive.org/details/run-magazine-38/page/n77/mode/2up. 

# Article
Ifs a test of wits and strategy when you accept the challenge of Twiddle, a twof)layer C- 128 game that involves some interesting twists.

widdle is a two-player strategy game for the C-128. It's writieti in Basic 7.0, except for a sliort machine language subroutine that's poked into the cassette buffer when the program starts.

The object of Twiddle is to wipe out all your opponent's pieces before he or she wipes out yours. The rules are deceptively simple; once you start playing, you'll discover more and more subtle and complex strategies. To play the game, simply type in Listing I and type RUN.

The progi^am will first ask wliether you want to play the standard game. To choose this option, just press the return key, and the screen will blank out for a few seconds while the program sets up the boartl. {It's possible to vary (he rules from game to game to make it more challenging for advanced players or to introduce a measure of chance. Exactly how you do this is explained later.)

Soon a five-by-five square grid will appear on the screen, labeled wiUi the letters A through E on the left (one letter per row) and the numbers 1 tlirough 5 across the to|) (one number per cokimn). Each square is identified by specifying its row and column; for example, die square in the upper-left corner is Al, and tbe square in the lower right corner is E,5. Player I's pieces are the red squares in the top row of the board (squares A1-A5); player 2's pieces are the blue diamonds in the last row (squares EI-E5).

## The Basic Moves

When the game begins, player 1 (the red squares) has the ftrsl turn. A turn consists of three moves, which can be made by a single piece, or split up among multiple pieces as desired. To specify a move, just type the location of the starting square, followed by the destination square, and press the return key.

For example, to move from A2 to B2, you would type A2B2 < return > . If you make a mistake, use the delete key to erase one character at a time. You must make the correction before you press the return key.

Figure 1, which shows a possible configuration of the game board, will help you to visual i/e the movement rules as they are described. Each square on the board contains from one to four arrows. The placement of the arrows is random and varies from game to game.

For a piece residing on a given square, these arrows indicate to which other squares that piece may move. For example, square B2 in the figure has two arrows, one pointing to the right and one pointing down. This means that a piece at B2 may move to eitlier 113 (one square to the right) or C2 {one square down). It may not move to either of the otlier two adjacent squares, Bl or A2, because there is no arrow pointing in eiUier of those directions. (Pieces may be moved only horizontally or vertically, not diagonally.)

If a piece is on the left edge of the board, say, at Al, it may "wrap around" to the right edge of the board (square A5, in this case) if there is an arrow pointing to the left, as in Figure 1, More generally, if a piece makes a move that would send it off the grid, it wraps around to the opposite side of the board. As another example, the piece on A2 could move lo A3, or it might wrap around to E2.

A piece may not move onto a square occupied by another piece of the same color. For instance, the piece at Al may not move to A2. Moving onto a square occupied by an opponent's piece captures that piece and removes it from play (which is, of course, the object of die game). In Figure 1, the piece at B2 can capture the piece at B3. Ft cannot, however, capture the piece at A2, becau.se there is no arrow pointing from B2 to A2.

## Rules of the Game

Much of the strategy of the standard game hinges on the following rule: When a piece moves out of a square, the arrows in that square rolatc clockwise 90 degrees. For example, Al contains two arrows, one pointing left and the other right. When a piece moves from Al to A2 or wraps to A5, the arrows in Al rotate one turn clockwise and now pt)!nt up and down, 'I'hc next piece diat moves into Al will have lo exit by moving to Bl or wrapjjing to F.l, as that's where the arrows now [joint.

If desired, you can "spend" a move by specifying the source and destination to be the same square. For example, moving a piece from V3 lo C3 uses up a move bui does lujt change the position of any odier (liece an the board. It does, however, make the arrows in C3 rotate.

There are two other rules in the .standard game. First, player I's pieces may not wrap around froni the top row to the bottom row {even if the

arrows in the square would allow such a move) until each of player I's pieces has moved at least once. Likewise, player 2's pieces may not wrap around from the bottom to the top of the grid until they satisfy the same requirement. Mie purpose of this rule is to prevent one player from gaining an unfair early advantage by wrapping around on the first move and wiping out several of his or her opponent's pieces.

As I mentioned earlier, a turn consists of three moves. Starting with the sample diagram shown in Figure 1, suppose the diamond player elects to move as follows:

/. C3— B3 Captures the piece at B3

and makes the arrows in C3 rotate.

2. Bl — Bl Makes the arrows in Bl rotate, but no piece changes position.

3. Bl — Al After mo%'e 2, an arrow points up from Bl; this move captures the piece al Al and makes the arrows in Bl rotate again.

Toward the end of the game, few pieces will be left on the board, and the players will be spending most of their time lr7ing to stay away from each other. Twiddle contains a rule that is designed to ensure that the game will eventually end.

If 15 turns elapse without any piece being captured, the number of moves per turn increases by one, from diree to four. If 15 more turns elapse, the number of moves increases to five, and so on up to a maximum of six. As the number of moves per turn increases, it becomes harder to stay out of reach of enemy pieces. The player who captured the last piece is the first player to have a turn with the increased number of moves.

## Altering the Game Parameters

That's all there is to playing the standard game. Since different players might wish to use different rules and difficulty levels, you can specify certain parameters at setup cime. Remember that when the program starts, it asks whether you wish to play the standard game, and a default answer of "yes" is displayed. If you'd like to change one or more g;ime parameters, press the cursor-right key to change to "no." Then press the return key, and you'll be asked to specify the size of the game board.

The default size, five-by-five, will be displayed, but agitin you can use the cursor-right key to loop through all

the possible choices. (Use the cursorleft key to cycle backward.) You can choose any grid size, from three-bythree up to six-by-six. Press the return key to lock in your choice.

The next parameter you can set is the number of moves each player gets per turn. The default is 3, but you can change it to any value from 1 to 6.

You can also specify how the arrows should rotate when a piece moves out of a square. The default is one 90degree rotation (clockwise), but you can specify random rotation, in which case the arrows turn 90 degrees anywhere from one to four times, or no rotation, which means they won't turn at all.

Finally, you can override the rule that forbids wrapping from the top to die bottom of the board (and vice versa) before all the pieces have moved at least once.Just cycle to "yes" when asked whether you want to allow immediate wraparound.

## Permanent Modifications

After playing the game several fimes, you might discover that you always begin by changing the size of the board or increasing the number of moves per turn. If you like, you can customize the program so that it uses your preferred start-up parameters as the defaults for the standard game. This is done by modifying the values of certain variables in line 10 of the listing. (Be sure to save the new version of the program after making any changes.)

For example, you might decide that you'd like the default game board size to be six-by-six instead nf five-by-five. You can specify tliis by changing the value assigned to the variable BD from 5 to 6. From then on, when you choose the default setup, the board will be six squares on a side instead of five.

Here's a summary of the other variables you can change and what dieir values mean:

— RR specifies the amount of rotation applied to the arrows in a square when a piece moves out of the square. The default is I, but you can change it to (no rotation) or 4 (random rotation).

—The default number of moves per player is 3, but you can change this by modifying the value assigned to the variable NM. — Another default is no wrapping from the top to the bottom of the giid until a player has moved each piece at least once. You can modify this by changing the value assigned to the variable WF from - 1 to 0. — During play, the number of moves available to each player per turn increases by one if 15 turns elapse with no piece on the board being captured. This is controlled by the value of the variable TX, Changing this value to 9, for example, would make Uic number of moves per turn increase if nine turns passed without a capture. If you never want the number of moves per turn to change, set this value to some extremely large number, say 99999. — Finally, the default background color of the screen is green (6). You can alter this by changing the value assigned to the variable FC.


# PROGRAM: 

10 BD=S:RR=1 :NH=3:WF=-1 :TX=15:BC = 6:FC = 1 :VOL0:GOSUB103(i:VOL8:G OSUB86p:FAST :Rt:M*84

2t DIM XX( T!) ,X$(7) ,2(36) ,ZZ( 36t ,I-'M( 36) ,NP{2) : CO LOR iljBC: COLOR 0, BC: COLOR 1 ,FC : REM* 196

30 BU = " " : READL : F0RK = 1 TOL : READN : B1$=B1S+CHR$(N) :NEXT :REM*4

40 B2$ = " " ; READL : FORK=1 TOL : READN : BZ$=B2$+CHR$(N) :NEXT :REH*160

50 F0RJ=1T07:X$(J)=""! READL: FORK = 1TOL:READN:X$(J)=X$(J( + CllR$( N):NEXTK:NEXTJ :REH*166

60 FORK=2B16T028 51 : READN : POKEK, N : NEXT: GRAPHIC! , 1 :X=1 5 : Y=1 5 :WI DTK2 :REM*84

70 F0RJ=1T0BD-i-1 ;DHAW1 ,X,Y TO X+'l 0*BD,V:Y=Y+30:NEXT :REM*3'1

80 X=lS:Y=15:F0RJ = 1T0QDt-1 :DRAW1 , X,Y TO X,Y+30*BD:X = X + '10:HHXT

:REM*52

90 CKAR1 ,4,0,MIDi("1 (4 SPACEs!2( 4 SPACEsn(4 SPACEs)4{4 SPACE sl5{4 SPACEs)6",1 , (BD-1 )*5-t-1 )

:REM*16

100 F0RI = 1T0BD;C!iAR1 ,0,2 + (I-1 1*3

-l■I■^(I>3! ,MIDS("{CTRL AH CTRL

B)(CTRL C){CTRL D}(CTRL 2}(

CTRL F)",I,1 };NEXT :REM*146

110 REM GOTO 32 : REM* 100

120

130

1 40

1 50

160 170

180

190

200

21 220 230

240 250 260

270 280

290 300

310

320 330

340

350 360 370

380

390 400

410 420

XX(1 )=32:XX( 21=17: XX(3}=50:X X(4)=27;XX(5)=32:XX(6)=40:XX (7)=18:XX(8)=27:XX(9)=3 3:XX( 10)=28:XX(11 )=33:XX( 12)=2B:X X(13)=32:XX{14)=27 :REM*172 FORJ=BD+1TO36:FM(J)=0:NEXT:X =BD*(BD-1 ):FORJ=1T0BD:FH( J)= 1 ;FM(J+X)=1 :NEXTJ :REM*226

FORJ = 1 TOBD :ZZ(J) = 5:P1=5:P2=J :GOSUB250:NEXTJ:NP(1 )=BD:NP( 2)=BD :REM*190

F0RJ=BD*(BD-1 )+1T0BD*BD:Z2(J )=6:P1 =6:P2=J:GOSUB250:NEXTJ :REM*106 FORJ=1TOBD*BD : REM* 96

JJ=INT(RND{1 ) 'I 7)4-1 ;IFJJ>15T HENJJ=15 :REM*186

IFJ<BD.^1T^tENJJ=JJAND2 54:JJ=J 0OR4 :REM*120

IFJ>BD*(BD-1 )THENJJ=JJAND251 :JJ=JJ0R1 :REM*2

IFJ J = 0THEN 17 0; ELSEZ ( J ) = JJ : PI =JJ:P2=J:GOSUB220;NEXTJ

:REM*194 SLOW;PN=2:GOTO290 :REM*1 48

L=P1 :F0RCC=1T04 :REM*12

P1=L AND (2(UP ARROW) (CC-1 ) ) :IF P1 THEN P1=CC;ELSE PI = -CC :REM»164

GOSUB 250 : NEXT : RETURN

:RE>1*58 R=INT( (P2-1 )/BD) :C=P2-BD*R-1 :IFC<0THENC=BD-1 :REM*192

IFPl =50RP1 =6TUENBEGirJ: IFP1 =5 THENC0LOR1 , 3 : ELSECOLORl ,7:BE ND :REM*225

IF PK0 THEN BEGIN:PP = 0:IF A BS{P1 )/2 = INT(ABS(P1 )/2)THENX $ ( ) =B2$ : ELSEX$ { ) =B1 $ :BEND t ELSE PP=P1 iREM*193

K=[ABS(P1 )-1 )*2-^1 :LOCATEXX(K ) + 40*C,XX(K+1 ) + 30*R:GSHAPEX$ (PP) ;C0L0R1 ,1 iRETURN :REM*5 PN=2 :REM*73

D0:HC=MC+1 :IF MOTX THENIF N M<6 THENNH=NM+1 :HC=0:GRAPHIC 0: PRINT" {SHFT CLR){10 CRSR D Ns)(3 SPACES) NUMBER OF MOVES PER TURN IS NOW"+STRS(NH} :F ORK=1TO2200:NEXTK:GRAPHIC1

:REM*15 BF=1 :F0RJ=1TO 600 :NEXT: PN=PN -flt2*(PN = 2):FORNl = 1TONM:P1 =P N ;REM*155

DF=0!GOSUB5S0:GOTO340:REM*97 CUAR1 ,34,16,"DAD":C!1AR1 ,34,1 7,"M0VE":S0UND1 , 3200, 35 : FORK =1TO1600:NEXTK:CHAR1 ,34,16," {3 SPACEs)":CHAR1 ,34,17,"{4 spaces)" :GOTO320 :REM*151

IFP3=P4THENBEGIN:IFZZ(P3) OP N+4THEN330:ELSE4 50:BEND

:REM*25 IPPNslTHENPI a1 ;ELSEP1=BD*(BD -1 ) + 1 :REM*145

K=0:FORJ=P1TOP1 +DD-1 :K=K+FM(

J):NEXT IF PN=1 *{ED-1 )

IF PN=2

P4<=BD

AND AND

AND AND

:REM*227 P3<=BD AND P4>BD K AND WF THEN330 :REM*209 P3>BD*{BD-1 ) AND K AND WF TMEN330 : REM* 187 IFZZ(P4)=PN+4 OR aE(P3)<>PN+ 4 TilEN330 : REM* 169

R1=INT({P3-1 )/DD) :C1=P3-BD*R 1-1 :R2=INT( (P4-1 )/BD) :C2=P4BD*R2-1 :REH*95

IFNOT{ (ABS(R2-R1 )+ABS(C2-Cl )=1) OR {ABS(C2-C1 )=BD-1ANDR 2=R1 ) OR (ABStR2-Rl )=BD-1AND C2=C1 ) ) THEN 330 :REM*189 D=0:IFC1 <>C2THENBEGIN:IF1CW

1=C2)0R(C1-(BD-1 )=C2)TUEND=2 :GOTO440:ELSED=8:BEND:GOTO44 :REM*175

430 IFR1 <>R2THENIF(R1+1=R2)OR{R1 -{BD-1 )=R2)THEND=4:ELSED=1

:REM*113

440 IF(Z(P3)AND D)=0 THEN 330

:REH*179

450 ClIARl ,34,5,MID$("{6 SHFT Qs ) ",1 ,NM-NI)■^MID$("^6 spaces}" ,1 ,N1) :REM*3

460 IF ZZ{P4)=0 OR ZZ(P4)=PN+4 T HEN480 :REM*243

470 GOSUB1030:K=1-{PN=1 ):NP(K)=N P{K)-1 :IFNP[K)=0THEN DN=1

:REM*235

480 P1=7:P2=P3:GOSUB250:Pl=PN+4: P2=P4:GOSUB250:ZZ(P4)=ZZ(P3) :IFP3op4THENZZ(P3)=0

:REM*151

490 FM(P3)=0:FM[P4)=0 :REM*223

500 IF RR THEN BEGIN: IF Z(P3)=1S THENJ=1 :ELSEJ=INT(RND( 1 ) *RR ) ■fl :BEND:ELSE 530 :REM*245

51 FORK2=1TOJ:POKE2 51 ,1 :POKE252 ,Z(P3) :SYS2816:Z(P3)=PEEK(25 2) :REM+169

520 P1=Z{P3):P2=P3:S0UND1 ,31 00,2 :S0UND1 ,42000,20,0,3000,460: GOSUB220:NEXTK2 :REM*218

530 IFDNTHENA$="(16 SPACES)" :BE= " PLAYER" + STR$(PN)-i-" WINS! " :CHAR1 ,12,11 ,AS,1 :CHAR1 ,12,1 2,BS,1 : CHART ,12,13,A$,1 :FORJ =1TO4000:NEXTJ:GRAPHIC0, 1 :EN D :REM*222

540 NEXTNI : LOOP :REM*17B

55 X=34:X1=X+NM-NI-DF:IFX>X1THE N580 :REM*250

560 F0RX=XTOX1 :CHAR1 ,X,5,"{SHFT Q)":IF BFTHENS0UND1 ,10000,11 ,2:FORK=1TO120;NEXTK:REM*106

570 NEXTX :REM*8

580 CHAR1 ,X,5,MID$("{5 SPACES)", 1,NI) :REH*106

59 BF=0:CHAR1 , 34 ,6 , "PLAYER" :CHA Rl ,35,7,STRS(PN) :CHAR1 ,34,9, "MOVE" : CHARl ,34,10, "FROM" : CH AR1 ,35,1 1 ,"??":CHAR1 ,35,12," TO" : CHARl ,35,13,"??" :REM*8

600 X=35:V=11 :GX=0 :REM*84

610 GETKEYA$:IF(ASC(A$)=13)AND{G X=4)THENP3=(ASC(G$(1 ) )-65)*B D+VAL(G$(2)) :P4=(ASC(G$( 3) )65 ) *BD+VAL ( GJ ( 4 ) ) : RETURN

:REM*24

62 IF(ASC(A$)<>20)ORGX=0THEN650

:REM*104

630 IFGX=2THENBEGINX=X+1 :Y=Y-2:B END:ELSEX=X-1 :REM*234

640 GX=GX-1 :CHAR1 ,X,Y,"?":REM*26

650 IF1NT{GX/2)=GX/2THENIXS=MID$ r'ABCDEF",1 ,BD) :ELSEIX$=HID$ ("123456", 1 ,BD) :REM*174

660 IFINSTR(IXJ,A$)=0ORGX=4THEN6 10 :REM*42

670 GX=GX+1 :GJ(GX)=AJ:CHAR1 ,X,Y, A$:X=X+1 :IFGX=2THENX=X-2:Y=Y +2 :REM*162

680 G0T061 :REM*156

690 DATA USE DEFAULT SETUP VALUE S?, 2, "YES", "NO " :REM*110

700 DATA SELECT BOARD SIZE, 4, 5 B Y 5,6 BY 6,3 BY 3,4 BY 4

:REM*240

710 DATA SELECT NUMBER OF MOVES PER TURN, 5, 3,4,5,1 ,2 :REM*26

72 DATA SELECT HOW ARROWS SHOUL D ROTATE,3,"{3 SPACES ) 1 ROTA TI0N{2 SPACES)", "RANDOM ROTA TION"," NO ROTATION "
:REM*148
730 DATA ALLOW IMMEDIATE WRAPARO

UND?,2,"N0 "/'YES" :REM*216

74iS DATA END ;REM»138

750 DATA 9,0,0,0,(5,0,7,0,4,0 : H

EM nu :REM*18

760 DATA 12,0,0,0,0,0,0,0,0,4,0,

7,0 : REM B2$ :REM*158

770 DATA 9,16,56,124,254,0,7,0,4

,0 : HEM UP ARROW :REM*171

780 DATA 12,128,192,22 4,2 40,224,

192,128,0,4,0,7,0 : REM RICH

T ARROW :REM*219

790 DATA 9,254,124,56,16,0,7,0,4

,0 : REM DOWN ARROW : REM* 137

800 DATA 12,16,48,112,240,112,48

,16,0,4,0,7,0 : REM LEFT ARR

OW : REM* 109

810 DATA 11 ,252, 252, 252, 252, 2S2,

252,0,6,0,6,0 : REM PLAYER 1

:REM*127

820 DATA 11,48,120,252,252,120,4

8,0,6,0,6,0 : REM PLAYER 2

: REM* 69 830 DATA 22,0,0,0,0,0,0,0,0,0,0, 0,0,0,0,0,0,0,0,8,0,8,0

:REM*173 840 DATA 24,165,252,10,10,10,10, 101 ,252,133,252,165,251 ,208, 7,165,252,41 ,15,133,252,96,2 4,16 5,252,16,1 ,56,42,133,252 ,198,251,76,11,11 :REM*13 850 GRAPHICl , 1 : SPRSAVl , YS : LOCATE ,0 :GSHAPEY$ ; SSHAPEYS ,0,0,6, 6 :GETKEYAS !GRAPHIC0 ; END

:REM*185

860 PRINT" {SHFT CLRKCRSR DN)"TA

B(15>"GAME setup": print" (2 C

RSR DNsH3 SPACES yUSE <- AND

-5 KEYS TO VIEW CHOICES": PR

INT"(CRSR DN}{3 SPACES ) PRESS

{CTRL 9}RETURN(CTRL 0] TO L

OCK IN SELECTION (2 CRSR DNs)

":X=1 :REM*241

870 DO: READ A$ : IF A$="END" THE

N RETURK : ELSE READ N

:REM*199

880 F0RJ=1T0N:READTS(J) :NEXT:PRI

WTTAB[( 40-LEN(AS))/2)A$"(CRS

R DN)":J=1 :REM*171

B90 PRINTTAB({40-LEN(T$( J) )-2)/2

)"(CTRL 9) "T$(J)" (CTRL 0){

CRSR DN)(2 CRSR UPs)":GETKEY

K$:K=ASC(K$> :REM*231

900 It' K=13 THEN940 :REM*99

910 ir K=157 THEN BEGIN :J=J- 1 : IF

J=0TUENJ=N:BEND:GOTO890

:HEM*23 920 IF K=29 THEN BEGIN: J=J+1 :IFJ >NTHENJ=1 :BEND:GOTO890

:REM*191

930 GOTO 890 :REM*39

940 ON X GOTO 950,960,970,980,10

00 :REM*225

950 IF T$(J)="YES" THEN BEGIN:RE

AD X$ :IFXS="END" THEN RETUR

N:ELSE95 0:BEND :REM*15

960 BD=VAL(MIDS(T$( J),1 ,1 ) ) :GOTO

1010 :REM*155

970 NM=VAL[T$(J}):GOTO1010

:REM*1 51 980 RR=1:IF J>1 THEN BEGIN : IF J=2 THEN RR=4:ELSE RR=0:BEND :REM*89 990 GOTO1010 :REM*199

1000 WF= ( T$( J)<>"YES") :REM*103 1010 PRINT" {2 CRSR DNs)":X=X+1

:REM*209 :REH*179 1 70 : PLAY"CDEGREWG" :F0

1020 1030

LOOP

TEMPO

RJ= 1 TO450 :NEXTJ :MC = :

RETURN REM*54