local REPO = "xiano43/nocturne-script-"
local RAW = "https://raw.githubusercontent.com/" .. REPO .. "/main/"
local API = "https://api.github.com/repos/" .. REPO .. "/contents/status.txt"
local g = (getgenv and getgenv()) or _G
local Http = game:GetService("HttpService")
local http = request or http_request

if hookmetamethod and not g.XianoBlokNotif then
    g.XianoBlokNotif = true
    local lama
    lama = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
        if getnamecallmethod() == "SetCore" then
            local jenis, isi = ...
            if jenis == "SendNotification" and type(isi) == "table" and isi.Title == "Auto Jump" then
                return
            end
        end
        return lama(self, ...)
    end))
end

local function kabari(teks)
    pcall(function()
        game:GetService("StarterGui"):SetCore("SendNotification", {Title = "Nocturne", Text = teks, Duration = 8})
    end)
end

local function serverOn()
    local ok, s = pcall(function() return game:HttpGet(RAW .. "status.txt?t=" .. os.time()) end)
    if not ok then return nil end
    return s:match("^%s*ON%s*$") ~= nil
end

local function isiScript()
local data = [=====[
local src = [====[
`#6$nq,ii=xpcall(function()if not game:IsLoaded()then`#7#.`#5$:Wait()end `#t$bR=`#V#GetService("Players")while`$%#bR.Local`#>$ do task.wait(0.1`#w# print("[Nocturne|Xiano] script mulai dijalankan")`$Q$K`$P0Lighting`#F&bS`#G0UserInpu`#5&`#O'c`#O0Run`#I-h=`%L-`#:$ar=workspace:FindFirstChildOfClass("Terrai`%8'g=(getgenv and `#/%())or _G if g.`&-#Cleanup `'f#`(9$`#=,`'i)`(R& fc(bd)bd.ResetOnSpawn=false bd.DisplayOrder=9`#$# bd.ZIndexBehavior=Enum`#7-.Sibling`$W%`)p+syn`%D#syn.protect_gui`%2$`#8-(bd`%0#end`&4%nr={`#u(return h`*I#For`&r#`*3&Gui",10)end,`#V'
`#W&gethui`'$&hui`+3#`#L(`#K'`(k.CoreGui"`#R#}for uI,ns in ipairs(nr)do`':%nt,ij=`&+$ns`,q#t`$C#ij`%n$`#J%u`#G%`$N(bd.Parent=ij`&%#if nu`#b#`#>'`#i$`%#%true `&R%`#'#`#;%`(I$end `%&#J,nv`%&)`&u2`*n,`&w*`&H5`&sg)do`)V/`&C$ik=nv()`%9#K,nw`%9*"FFlagBy`+j#","`#+#Key"`#v#`#f%l=ik`'F$k`%W.nw)if il`&s$il:Destroy`1E$`*N&`,f1a(nx,ny,nz`$w%fd=Instance.new(nx`%+#nA,nB in `)C%y)do fd[nA]=nB`'k$`(i'nz`(1'`$K$`)r(C="XIANOGANTENG"`0f%e`$C,"Screen`'%#be.Name=`&8(be`.j3e.Ign`'[$Inset=`)t#fc(be`1x&f,fe=Color3 .fromRGB(240,`#'%),`#@.140,`#'%`#k%C=a("Frame"
,{Size=UDim2`#W$Offset(330,184),Position`#G&new(0.5,-165,`#,#92),Background`$N$`$u/10,`#&#),BorderSizePixel=0,Active`%j#},be)a("UICorner",{`#,$Radius`$S#`$Q$,10)},C`#P$Stroke`#P#lor=bf,Thickness=1.5`#K%TextLabel",{Text="`7E,",Font`2u$Font.GothamBold,Text`&O#16`#/#`%c%bf`%w)Transparency=1`&a/`'-)16`&/#`'K5`(F#2)`$6#XAlignme`$i&`#7,.Left`%W7Masukkan key untuk lanjut / Enter`#<#to continue`&%5`%y)1`%y*fe`%yV34`%y7300,16`%yK`+R$dl=`&*%Box`&('",Placeholder`#6$KEY`#9+`%G(`(S,`)2B4,Clea`$'#OnFocus`.I$`,78`+8$0,0`,[*`&d*
=0.3`&g=62`)e898,32`,A(`,q?6)},dl`,q3fe`,q*`#J#`4H%m`';'utton`*C, / Login`,yD3`'F*`/a.8,8,8`01B20,205,235`100`-J.`*M8144,3`0*)`&dCim`&:&o`&:5Discord `0A&`&=D2`0;7`&)545,`#&#`&&<70`&'to`9R&f`&'&`0_,`0,M`7d/55,120,12`,_7`3D@4`,[=0`0G$Wrapped
`6g#`0YF`#K#Y`#K1`#7(.Top`1+(nD`)Q5X`)BD4`6ZVnew(1,-34,0,8`&586,2`/o$`30%m`?O.ip`AD&nE=(dl`%j#:gsub("%s","")):upper`O?$E==nC`@c$dm="ok"else ff`#^#="Key salah / Wrong key"`A*&im.Mouse`&Q$1Click:Connect(ip)dl.`3Q#Lost`#;'`CC'nF`$Q#F`B5%p`B-')io`$&9`D.(`Jt2etclipboard`Ji%`#5)("https://d`/#$.gg/8JYyMuXaU`EC#`$N#`&#'Link `/O&disalin /`#5'link copied"`#W%`(y'`#o#nD`%BCdm="abort"end)`O@)KeyOK`'q+`'G#`(r%g,iq,bT C.`Qn#Began`$,0bU)if bU.`R?'Type=`+F$`#7+`%%+ or`#XDTouch`$u$`$c&=
`-z#bU.`+f&,C`#.' bU.Changed`&/1`%$-Stat`$E/`#8#.En`(^%fg`F/%`Hm*end)bS`&=$`$<7fh)if fg and(fh`&FFMovement or `#YC`&G#`YG$`6k%r=fh`&6'-iq `&D(`/:*bT.X.Scale,`#.#`//$+ir.X,bT.Y`#?(Y`#?)Y`&&'`Z'(dm`Ys4be`LZ(if dm~`*7#`Pq*`ZB#;`'v)
`*t(PilihEvade`QL+end`^m%gui`Kb8 gui`Kd*`#t#"`#9#`Kh1gui`Ki6gui)`$?%`7m#`K#$,{AnchorPoint=Vector2`J['0.`9k/`3?#`&z#`#E(`3a(`D>.20`7y+`8O+`K=B},gui) `K3If`#Q%`A>-`$A-`NU+`KM-f)
`;53`'I# S`bi#"`768`KhO`$l%`7a$1,1`'A3`'#%`&K$`'?)`#Y$0,`KS#`%5#`(_$pilih
for i,nama`V&+`*_$Overhaul",`#4%Legacy (Coming Soon)","MemeDash`#<-}) do`$<%t`;>4nama`E#EAuto`#c$`(*$i==1`)a0i==1`Wi#`)j.`Dv) or`#B.35,`#&#`>S$`#r=`F=$`#l1110,`#'%`'u:16,4+i*46`'z1-32,0,38`+#)`C)Ct`/z#`%+#`/m#t.`TX#at`5I3`(z$`.x$`8W#end
end
`1k(`#E#`1n0`#M#`14/`#p$gui`2/(
end)() `9@)d={target=0,shown=0,total=28,segs={},t=0,win`#0#}`[&'D`2'8D`2$*Loading"D`2#2D`iS,20`#$# D`283D`ilJfc(D)d.gui=D`4S&`$Y%G`#7#`&l#delay(30`dD)`?T.D`bS+`#'#`3^)`QVX=0.4`D>/`3z$`/z#`3*-
`[E.D`M8&s=7`gv#nG=1,2 do`#1#dn=1,is`c-(it=112-(dn-1)*10`?D&i`6,=`_h(`5c-`FF+it,9`$*&0.7`PyA235,236,24`a_+`&G-08`642D`MaC1,`60#i`#P$Gradient`62,Seque`+?&`$t.70,74,86`dw0252,`#'$5)`$2$d.`,I#[#`#,%+1]={f=fi,len=it,base=-78+`&J%(92/(is-1)),i=dn,side=nG}`Hb&`fj%g`'rL`Nu2`;%7`(=+400,215`(5A8,8`;%$`(072`(0X0,12)},bg`YY3`)n45`;?%`$T,6`;P+2`#z#`,2%u`Sn4NOCTURNE`PG6lack
`8-(4`;>1`P%&`.@$`SrQ`&$#`'v+`;Z(56`&>)`+LQ250,`#'$2`mK11`V*%35)),Rota`$s#90},iu`'^;`%n)`'R-7`@*.`#p$`+JD`nI80,0,7`W?8`o4#`0UB`Cs#2,2`+H;7`+G2`)s'`U+'dp(nH,nI,nJ,nK,nL,nM,nN`wE&`*@2nH`*8$nM or `[98nI`*8*nJ`*(AnK`&A$nL`Z4.nN`$;'`Z:-Center`%U#`up#p("S O F T W A R E",13`)_075,177,185),`+K278`#;'`+F(18),`B92)dp("[",14`$7050,152,160
`$823`$9+`cG+,18)`$(#]`$(>`%$--44,`$%=`4&%h`4&H`+T<`C.#`+U640,64`j1B4,`$p$`+85`3_D4)},bh`3^D20,222,2`di#`.t'2`/9.15`#y&`3R0/`#$%`3R:`gRG10,212,2`gR;`'z71`'x61,-18,0,-1`'w77`4A$`gZARight`&4#`6o%v`)m*`iE:0,1`l:-`$n%2`N3#`)HB6,6`q)#`)E1`(pD
190,192`Sg$`4j+`(s.35},iv`,Q&V=d.`H@#`C-#fj=1,bV`C-(fk=(fj-1)/(bV-1`h1&O`%;00+180*fk,64+176*fk,74+172*fk)d.segs[fj`?c#`''9new(`$?%bV,`Lv#`'*1/bV,-1,1,-6`6/B2,22,2`'/4iv),c=nO`@p#d.label`<j4`I7%...`pg@`sS+`>T;`pgS2,`pf:2`4P$`pQE`*3#d.pc`Te'`%s,0%`vGQ`%og`,p%62,0`%m:5`%lG`.c(dp("Made By`y0' team",12`6kG`5L#,-3`#9&
`9*,)d.conn=bc.RenderStepp`TQ2iw)d.t=d.t+iw`-L%nP=math.sin(d.t*3.2)*16`.$#uL,af`Zv)`Iq%)`.4(l=af.base+nP+`#n.-af.i*0.35)*6`Ns&x`$=$rad(fl`2-&y,iz`#;$cos(ix)*af.len/2,`$#'`#9* if af.`Js#`WL&af.f`ia30.5,195+iy,0.5,-62+iz)`#R#`Cy'fl `tn#`#k;-195-`#l:180-fl`mM& d.`W@$`#+%+(d.`WZ$-`#5%)*`%W#min(1,iw*9)if `#6#abs`#Q0<0.2`r)%`$('`#F$`Mr)nQ`&p$floor(`#L%/100*bV+0.5)`So#R,iA`(S+se`(R$iA.f.`1l/nR<=nQ`_k#iA.c`_W(`2'1`%v$pct`ud$`$[0`$T#.."%`tc#`tB)`E1&as(nS,iB)`%X&=nS if iB`$P#`2j%`&.&`#0#`$:$iB`&-#`^f+4`$0#`F8(.finish(iC`$-(10`VP&nT=os.clock(`oY%`%/%<99.5`$N#`#D'
)-nT<`Wb#`$A*03`$A#if`%#9"Selesai"`%).4`Zq/`.Z$:`y=#`.L$`Zu#`#J0`b1+end)`^:0nil`&p#C`$d$`#j$iC`rL& as(6`i.#uat modul..."`9g&U=(typeof(setfflag)=="`$Q&`#J&`(A(J(nV,nW)if nU`$@*`#e&,nV,tostring(nW)`$V'`#p$m={}`KN.q(fm,nX`,O#[fm]`$$#`#-#`&F.`#9$=workspace.DescendantAdd`2G2nY)`bZ%fer(nX,n`uj#`*v2dr(fn`$S%n`$S'n`$S,`#5#`'C#`%Q,`#l(s(`Ma%{bucket={},count=0`;U#`#S-f(bW,bi,dt,nZ`'h&_=`)0.bW.`#u$[bi]=`#1+or{}if `#7+[dt]=`$x#`%A#`#?0bi[dt]`xL#`#-#=nZ`j@#if n_`#X'`%1#+=1`%i7u(fo`0P$0,n1 in `0O$fo`$?%)`dV%n2,n3`#C(n1)do`)b%`%a(n0[n2]=n3`jv#`$B&`#r'={}fo`$e$=0`$_2L(n4,n5,n6`,t/game:GetService("Starter`k$#:SetCore("SendNotific`5(#",{Title=n4`;Q#=n5,Dur`5D$n6 or 4}`)y-w=ds(`,b.fp(`,[#W:IsA("ParticleEmitter")or`#>&Trail`#4*Smoke`#4*Fir`#3+Sparkles`#7*Beam`#3*PostEffect")`(X#f(w,W,"Enabled",`mZ#)else`$w(BasePar`#V-CastShadow`#Y'`)C4fq(n7`)z#7`:O%J("FInt`=T%`#j#Intensity",0)`#D#FlagDisablePostFx",true`(M/if setfpscap`$.$`#2'(999`$g&)f(w,K,"Global`$C$s`%3&`#?%FogEnd",9e9`#6&Enviro`A*#Specular`fg#",0`#F1Diffuse`#E'`%%.sethiddenproperty(K,"Technology"`W$$`#4(.Compatibility`*1#if ar`%d$f(w,ar,"Deco`*^$`%I*ar,"WaterWaveSiz`%,'`#<,peed`#=/Reflec`tM#"
,0`9=$or uM,n8`<3)`3U':Get`3X(s()`.p#p(n`;c$`#b#N,n9`#b)K`#W7`(.$dq("lag",fp`*c# dr`#4$)du(w`#F#`_r%w`/4$`*L)aK`-N2iD(ag`&h#g`+T.and`y*#`#=&Terrain`+p'aK,ag,"Material`(#%`#2&.SmoothPlastic)`#R'`&n*,0`-'&`$2&Deca`.a$`$D(xture`$D.`Im*",1`#n.SurfaceAppear`$:#`#f$`*M.ag`;r,aK`4W?fr(oa)if oa`*C%or uO,ob`)*GiD(ob`(K'block",iD`(M(`#6$)du(aK`(P*`$p&`(Q*t`(Q3E(M)if M`&3$Mesh`1++at,M,"`0?$Fidel`08#`(;#`#8,.Performance)`#[&`'f%ID",""`'J&`$9%Shi`$6/`#7#Template`#W1Pants`#W-`#7#`#W9`#z#Graphic"
`#b,`#:&`#Y1pecialMesh`$>-`%M&d`#Y$`(y4iF(oc`(y#c`45(D`3m#`#f%QualityOverride`5p'`4%#`#Q$Int`#P4`2F5tings()`'k%ing.`(I&DetailLevel`Qz$`#<1.`#)#04`4q$or uP,od`+&HE(o`:B$`+&#urik",iE`+&)`#6#`+&#t`%7tDis`/S#Base`73$`,5*t`,5/fs=`4p#`(4/G`,J&oe`Ar/`$x3`'o%`$q)`#5*`'&%`/M#`%s/UserS`#z'`?3+UserGame`#B&").Saved`$<0`#:/`$N+`$G$`&,%oe`+(3H(iI)fs=iI`J6#I`+.*IntDebugFRM`$%*`*[(`d#&of=iG(`GY$spawn`%d)`Mf$fs`MD&
`L_$1)iG`Hq$`$u*f`N*#1 or 0`T^$`'VeAutomatic`'Xz`'X1`$C,`%Z%`EP$`'W(u`3n)dv`'o/J(o`9M#og`A.)`@e#ebugSkyGray`/b%`=d)`4v%u=ar:FindFirstChildOfClass("Clouds"`B6#ot au`$/%u=In`,v$`Xp#`#K'au.Parent=ar dv=au`H6$(u,au`D5)`$Y#`#9&`VD#"`ac01`st#`sx#`#O)ver",0.8`#6'D`C^'.7`>:(Q,ah`>:.`%U#ren`0d%f ah`4I%ky`4A'u,ah,"SunAng`Bj#`@_'`#=$Moo`#>6StarCount`<g*`$1%Atmosphe`<U)`#X$`%z6`db#`#'#`%z%h`Be#ay`#O120,`#'%`#O(Ha`$n,Glar`>S$`Lz&(u,K,"OutdoorAmbient`$+0
`'W+`az$`*04`DJ$du(u)if dv`XG%v`>C(dv`R^+`+l%u`3M0`+V&oh(ft)fq`#)#r(ft)iH(ft`,N&`Bu%+`=M1fu,fv,fw=6,1,`[/&dw,oi`,h/K(oj`%+#w`%+%w`Tm+dw`%.'`#l%x`VO)CurrentCamera `,N%dx`#p$`$x%`[b%oj`#9$oi=dx.`#U$Type `#1+`/P$`#3(.Scriptable dw`j:A`hS&L`$w7`%@%y=h.Character`&:&x=dy`bf$y`/<-("Head`[7'y`#L:umanoidRoot`AY$`&=$(iL`#V#fx`#*$y`,1$`&K)`5R%k=fx`i1'+fy.C`v##.LookVector*fu`#;)`nv#`#<&w+`#-$3`n?&fv,0)iL`#P%=`#W%new(ok,`$7)`T@$`<g#`'d;Custom`FY6ol(iM`c$&CamMult=iM`)A&`#<(Patched`3c*iN`<'/`#<#
om=h:WaitFor`'4%Player`)C$s",3`(u&O=require(om.`#H$Module`%<%`#0+Input`9w&n=iO.get`m&& `#2,=`$f'...`9d'`#1$*(`%m, or 1`:8'`%p/=iN`&4&iN`dp*`9EVMouseS`53#ivity=iM`@g'`g1)24`g2'fitur grafik`g9)bj`@z+dz,iP=`/l(bX=5`#/&aL=12`0-'A,fz`#a$,1`#8&fA,fB`#d*Y,dB,iQ`#K%20`#='fC`BD5R`dx& h`:%6`(a$`_D#or `_g/`#B$s").Local`#2$`)>%Gui`+>3o`<D'C=iR`#0'D=dC`.s$C`.s/AutoJump`$V#`%k%Z=dD`#S$D`#S7`/C#bZ`2Y+b`ea#`nC#D`ea%Z=`#j:`=_'`#o4`#s&`mM%`;L#R,dE`sZ*C`I94f dE.Name:lower(
):find("autoj`%9#and(dE`:j$GuiButton`'[#`#9&Valu`HQ#")`1r+dE`$p'`8:)`6B,`Sc(D(iS`KR$S,op`%5){"Activated","`,1#`$S$1Click`#7-Down"})do`3@&q,iT`0I/`$Z%iS[op]`^O%oq`v[$T`#*#`pe%get`8U%ions`pk+`1V)ot,fE`$3%`#U,,iT`$*#t`5<$E and#fE>0`(&)T,ou`%l)fE`ji2ou:Fire`W^$`&v)tru`IY$`)/)`%5%firesignal`%10`$G#U,ov`'8I`'%#if`$l/`$6((iS[ov]`$u#`)/*`$v/`#;%`/<$`)32F(b_`47&w`5b4 iU=`/6/Virtual`4z#Manager`.,&ox`#R0Gui`#/%"`3X#GuiInset`$1'V=b_`-m(AncestorWhich`E5$creen`/=)iW`<r=iX=iW`*:$W.ViewportSize or `:[$2
`:?#1000,1000`$)%aM=b_.Absolute`;n'`#7)Size/2 if `#8-.X<4 or`#:/Y`#:$aM.X<5`#-%Y`#-'X>iX.X`#:&>iX.Y`+2$error("tombol tidak terlihat`YH$`%h%Y=aM.Y+((iV`%o$V.Ignore`'8&`ew#0 or ox.Y)iU:Send`*L)Event(aM.X,iY,0`23#,game,1`QH$`Q&#0.05`#cA`6p$`#d%`QP*w`5Q3y(bk)bj=bk`&z#k`=M+Z=`72Bif i`43%`$,%G`um#r uV,b0`-O)iZ`LK3b0`LK%`*9(and b0 .`NL%`'(#b0 `4F#~=`IA$By`<m#"`#?-`#8#Key`/,%G[#fG+1]=b`Qt(`UI3`,k%z=os.clock`U^&bj`$M#`#:(-oz<6 `yE%uW,fH`1X*G`%O%fH`Q'%`#d#not fH`%I'`>_3`#C(=`/x&`>+'`)-*15`?r'`CE,aN=oo`t.#`Rw#`?r%`II,aN`7Q/`kG4N.`#F#=bk`bh$C=bk`Fp0dF=a`A7'`$*&`8q)`Kn$F=aN`)r-`02(`#Q(`;0$or aN`%(&fC~=`*i&`(1:A=fD(dF`#2&B=dF`$Z'Obj`yg#`6v#F(dF`7.#A`-f#B`7$%`%W#`'%4`,S(C(oD)bY=oD`#B)i={on`A=%min`tp#=-8,accel=300,fri`#g#=-8,sliding`#S$}`&k%G={`#Z$nil,JumpHeight`#2'Cap=nil`#R%fI`Cg,H={`#=%bl=setmeta`NJ#({},{__mode="k"}`@W&1`#f,I={}`Fg&fgToken=dI`%y/E(fJ)`9O%(fJ)~="string"or#fJ>3`:s%`>03X=fJ`?W%):gsub("[%s_%-]`lG#if X`?p&irstrafe",1`)5'`#@&`#=$acc`#@'`$A)"AirS`#a$`)e%`#Z&ground`#Z6G`#A#Acc`#Z.jumpcap`#X3`'i%`#V'==`#R#h`(3#"or`#5'power"
`#5%p`2b#`BN#`#G)`1($`$()`)%$`$+*speed`#W&`#l$`#6$`#a*`)m#`#Y#`'T-`Hk(.scan(bm`ED#1`/H2`AC(gc)~`?,.if bm`FV%m(`Yi$`$?)end b1`1<$`.+:F,fK`B%(gc`G.'not oF or`*8%K)~="`+I#`$N$`+8'`$WA`+[%J`,F'i_=#fK`#;&K=1 `4c$dK<=i_`4&#`,/.=dI `EB'i0=math.min(dK+399,i_`iL/for oG=dK,i0`#b(bn=fK[oG]`,l&bn)=`%T+`#K$N,i1`.x#0`63#i2,o`63#next,bn do i1+=1`mV#1>6`-G%N`[q#brea`1D$`$4&oH)=="number`$5*i3=oE(i2`:>#3`#j&N or{}N[i3]=i2`EM.N and(N.`-9' or N.`,i' or(N.`,@%`&u#N.`*f#`Jg%`(Y%bl[bn]`$Z*4`;[%oI,oJ in `8x$N`8w#4[oI]=rawget(bn,oJ`(e#`#l$=i`vb# dJ[#dJ+1]={t=bn,keys=N}`%:*end
)dK=i0+1`9$)`ve$H=dJ`*,6#dJ>`fX'`A')`2C(K`(r$uX,dL`Nq*H)`;P%i5,o`#=#`#<%L.keys`LH(fL=dG[i5]if i5==`1H)`&a+`ce%fL=bl[dL.t]`>)#`#/%`'k)`(0)fL~`)A#`:i)rawset,dL.t,oL,fL`WE+`/X.et`(^'(oM`G3&6=`*t$uY,dM`%q/`#H%7=dM`%g#`)J)if i7`A^*dN=o`_>#dN=`%#(dN`%_#M`%_)M.t]`#o)`SG&N`%Y$and`%X-M.t,i7,dN`*O%6+=`wk#`L).i6`AC8`)N(6`%v&8=-100`/e%`/W5if fI or i.on`%i*oN=#dH==0`w?$`Hd#30`(['1`BC.i8>o`@J%i8`Bv)`4G%`(3#`$;$`j)$K`xU'`+b)`aT(`$S%O={Slide`4'#,Carry`#3)Emoting`#5-e`#6+`<e&M,fN`,6/P`4i'Q,oR`Oe.
`4i&fM`+J%M`e)'`OE/ReplicatedStorage").`#@%s.Asset`k<(`#;%`-w)Y=fM`HM$`#F%From`I@$(h)fN=Y`1P#Y.DataRegistry or(Y.Movem`FB&`#2(`#M+))or`99#if `#p#`#L)`90+`#f)State or"Idle"`uL%`#c&`$U+`#g,`#>*:Get("`#p#")`#q'`+L'`#3'`M-'Q`*'$R`$F(`1C0i9(ja)i.on=j`qD#ja`*H%`*;%L("Infinite `).#","Aktif,`#2$ F`Cn% "..to`AJ$(i.`D-&`ug%i.`D2+`04.nil`Y13`2T(O,jb=`Os% m`#t#e=bc.Heartbeat`r90jc`*D&`-d(`;T)fO+=j`0o#fO>0.05`*k%O=`go'P=oO[oP()]=`=b$`%@)P`#_#P`&R'`%H*`&#)`(i%jb`#L3`%t&jb=fP`1Y&`%+$`$7%`/y$`H=&<=`T1#`,q#`Lr0`3-%O=`-r'oS,dP`-^%dO.
Get,dO,"Velocity`sw& oS`?U&of(dP)~="`rx%`BD*`$4)jd=`sA+dP.X,0,dP.Z`uS&Q=jd.Magnitud`HS&je=`%H(*9`2-#fQ>`2+$fQ<je`2d*jf=jd.Unit*`?['je,fQ+i.`KF#*90*jc`?h%dO.S`%Z.,`$w+jf.X,dP.Y,jf.Z)`:c+`4S%`8y$O`Lf%`#9,Val=26`)D'R`am/S`2,&jg`^g(`k:/Game`_8&jh=jg`%y#jg`#L/`n?'`#O%i=jh`#O$`X-.(h`V>#`/#&ji`#J$i`#y/`0h&`[Y*`%9'jj`%9'k,jl`d,5bo=`%e(oT`Vr/`7S#o`Vv/T`Vv$`U_*5)`#r%`+x)bo`_o+`3-'belum ada (masuk ronde dulu)`%F$if bo==fR`,?5oU,f`ko&`6O%,bo`,('U`$F+`#D% gagal:`1Z+fT`)a$`&N%m=fT.AirMov`Au#`E[#jm`Jy0`$(%`#N&`c@$ada di `'i'
`$)#`)z(`$)'(bp)jm(bp)if`+'.`Z:4`$q%n=h`8X(`'h#`#3)`ay6Humanoid`*K&aO=jn`*$$n`7V#Dir`nE$`go(3 .zer`>3#aO`.x(<0.`.Z$bp.f.a`>2&`#1#b~=`IP%`'u%V=h`vz%Scripts.`iH$CFrame`[($ aO=oV:`$C$ToWorldSpace(`.k+`$/$,0,`$F$`(.$aO`14,aO`14#aO.Z)`%1->0.`P_%bp:Accelerate(aO`0f#,`/A.`#4/`a</fR=bo`#5#print("Hook`(x':",jk and"berhasil"or("`*Q1jl))`.i'k,j`uc3oW(jo)`1R.j`'q#j`-5%`R5:X,oY=jj`;-#Air `Hw%,oX`$u#`%4+ `%++G`%+0oY).." (dicoba lagi otomatis)"`'m#`_d7Z(o_`%A,Val=o_`FC8`F)>`,g3`,T%p=fS`C0$j`OU$jp~`0%'jj`EB22`(f'as(44,"Memuat fitur gerakan...`4E'q,fU`bv%`5x'V=RaycastParams`*p#)fV.FilterType=Enum.`#I%`#:(.Exclude m.mov`>@?r`1p&`js%`#.#`Be$not dA`2h5b2`/q+`#8$E=b2`.I$2`/sFx`#V7`#O(RootPart`<w&(E`#U#x`#)#E.Health>0`xv+`%#)3=E`0x,`.P-`>S%Q=E.FloorMaterial~`'1$`#2&.Air`6(#`&B$bX>`1(+av`$5.`1y#v`1y-`*,*s`x+=jt=js`*E$s.`1r%Look`1/$ or x`#:1av`1P,jt`1P#jt`1P%`$c)>0.0`$d%av=av`1F#`PK'`5l.E:`6L#av`EO$`-y#if dQ`40+0=x`Kq#mblyLinear`?S& `#<6`3V-v.X*bX,o0 .Y,av.Z*bX)end
b3`qO'`'X)d`I_$b3`LL#`Pk*Q)>0.`[e%`,d'DescendantsInstances={b2`OS%ju`@+)`-.%(x.Position`Ao,0,-6,0),fV`/H#u`&-+1`ba$deg(`#,#acos`#-$clamp(ju.Normal.Y,-1,1))`p##1>8`GJ%Q`>y)E:Change`Lx#(`*k#`,D&`#6#`.y#Jumping`EI&W`'Y8`,@%4`'I,fW`)O#fW.Z)+`+H-*dB`'C#4 `)g)`E_$ax(150,aL`-R$b4=b4 `F)*`#D(end`)+Eb4 .X,`#f'fW.Y,0)+dB*0.5,b4 .Z`7u&`d.-`1F%`)<$(not jq or b3`$q$E`&L#`)r$`'&Kif fU`.t,jv`+lajv.X,fU,jv.Z`C9&dz>`>@%`+O0P)>0.2`)G%P`)G)`(r%X`(r>dR`(r-X`(r$X`L/'jw=(dR`(d)1`wv#dR`(N#
or `1i.`$J%Y`kS)`#f)+dz,aL`&f#Y>`#<*`%?$`&LEw.X*fY,fX.Y,jw.Z*fY`d>+if dA`77(`/<'`(()fZ`&A?S`&A-Z`&A$Z`OM(_=dS`OM/f0=(f_`&M&S`2s$`&M0`#;$fB+=j`5w#fB>0.1`(H%fB=0 fA=-fA`>$*1=3`;@&jx=fz*0.05`P0)r*60,3`$o&2`$V#f`$W$`0?)(f1-jx)/f_`0>$or `8#&o2`(1$sqrt`0u$`.-#-f2*f2,0)`A.&3`&?,-f0 .Z,0,f0 .X)*fA`$w&y=f0*f2+o3*o2`#8&z=f1-dS:Dot(jy`2W#z`,u,b5=dS+jy`%U)x,jz`v7#5`0H*aL`Ec%5=b5`0;%aL`&X#`0.E5 .X,fZ.Y,b5 `-I%`eU,f3,f4`?n%1`%>&o4={"carry","revive","pick","lift","help","save"`6'%dT,jA={},`um&`Q=(B(f5`'/&5=((f5 .A`#?#Text or""`DW#"..`#?#ObjectText
`#?*f5 `Rz$:lower`or%Z,o6`m$)o4`r1#f o5:find(o6,1`x^$`>h*`97'`_d)`V/$`*h)6`Er/7(f7)f3=f7`+T#6`Nb+6,f7`R^*f`n6%dr(`&w%`4J*dq`#9&,`<S'f8`/j#8:IsA("ProximityPrompt"`+l#jB(f8`%D$dT[f8]`;X(end`mT$`Id4jC`pX&_,f9`&W)`;5(Get`;g)())do jC`xn%jC%3000=`OC&`u@-if f9`%2=9`%2(9`%2,`oI%f3`e5(jD`EU1jE=jD`AZ$D`E#DjE`0K%or O`v+)T`)M%not O.Par`jX'dT[O]`rO#`dT%O.Enabled`7'.(jA[O]or 0))>1.`f/%`,6%U=`$%'`%5%F=(dU`&G$Base`$t$`2w#U`?R')or`#H'Attach`[C$`#J%`S*#`#O)`m#&jF`$m#jF-jE`#r(`Er)`74(f4,O.MaxActivationDi`AO$+4`'r$`%O#`9J(
`cK%`)y(if firep`(e&p`(e#`'7%`#<0(O`kI$O:InputHoldBegi`u[+O.HoldDur`$c#+0.05)`#S)End`Nd'`yV/`_>*4`#I+as(58`Nz-`-F# & farm`O'*,aP=Col`2k#fromRGB(240,`#'%),`#@.150,`#'%`#j%F`#g/120,205,23`2*&dV`#H04,`#&#`2L&8="https://instasize.com/api/image/3a1583c8c5706ab139cfa62c40739c4c3e5449f41a1efbe56dfcfa066b98e309.png"`$=%9`$=@635b17a6ebc681c930aa62386ee732eee3f63babc8e6926bae2493a60be298e4.jpe`$>&jG`$>(discord.gg/8JYyMuXaU`#J%Z=`I>&`7M#"ScreenGui")Z`50#="FFlagBy`Uc#"Z.ResetOnSpaw`jW&Z.IgnoreGuiInset`0F$fc(`=m&b6`#6$`#1%=`7<0H(jI`#P%pa,ga`hX/`4R%`yf#HttpGet(jI`Ml&pa`1+#`eW#ga)=="`YR$"and#ga`;H&`#k'`oS*J=(sy`ce$syn
.request)or(htt`X3$http`#<)`#3#_`#3% or `#.&if jJ`0u*pb,dW`%F%jJ,{Url=jI,Method="GET"}`%:#b`HC$W`%A(dW.Body`%F-`#9%`%K-`#9%`9A.`31#`^-0pc(jK`'=%gb=5381`47#pd=1,#jK do gb=(gb*33+jK:byte(pd))%4294967296`$6*gb`$52gc(pe,j`F2#not(writefile`%_#getcustomasset`#6#isfil`;p,nil,"executor`ji%support `#v'/`#r,"`eH#or u0,pf`9X){"jpg","png"})`8-(M=jL.."."..pf if`$W%(jM`$Z$`(E%g,jN`(E%`$?,,jM`(>#`rS%`x&,jN`2q+`0t%X=jH(pe`^j&dX`#W+`%r#`g+# download gambar`%U#if dX:sub(1,3)~="\255\216\255"`)q$`#C&4`#C#137PNG"`*m*img=dX:match('<meta[^>]-og:`0c#["\']`#5#content=`#5#([^"\']+)') or `#h2`#S4`#v(`$0&')`';#m`&[$img`#q%"^`16#?://")`;X%`&T#(img:gsub("&amp;","&"))`$W%`'2.Y`&L-=`&L-`$'$Y=`):#`<Z%`&[)=`&[(`#M'png`'P&`(0#Y`(00link buka`1)#bar jpg/`#^&`*A%O`*A(dY`*/&h,jP`1w/`+b'(jO,dX`2/%
`*P,(jO`21'`yX%P`*T,P`/=-`*.&membaca`*-*b.lagDur,`#,#Jump`#-$Busy=1,200`a?$`.g(`#B#Switch`=6#`#R'`h(/`#o(`58)aw=`#;$t`dv$w`c'%w.Text="FREEZE"aw.Background`:^$=j`#I&`#3%`:v/0,`#&#`='#`=A*1`;S&pi`V+/pj`@H$`Ow$`&3'0,15`n9%`Bw)pi<pj d`rd#`%73LAG SWITCH`%;3`%+.8,8,8)`%O,j`+Q*Z`F31gd=dZ`.v$Z`F3A`*U%Q`#X7`lF1`(Q&Jump`Z1%gd`[I+R=gd`VE6`#=7`Wz-R.X`*G)jR`iJ$j`hN%jQ`_CJ`/5&`*D(`NV.pk={"Downed","d`#,&Is`#7'Down`#5'","Knock`#H$ncapacitated"
`=Q.ge(jS`97&f=jS`(.)`/g%gf`,E+`$n(`79#1,gg`79)pk`K#%gf:GetAttribute(gg)=`,v$or jS`#@6`Qu3`$p%h=gf`)[.g`d/#g`/w$gh`K)%oolValue`JX$gh.`#1#`$+4`S%3`/Z)afkFarm(jT)`#0#On=jT`$d&i`+c1ax=gi`$a$i`NsET`dk%`'@$ax`Xx%`$=%`$h$`0s+afkR`#3#=a`qJ&`C7&7,jU`/?$huge,`Ro%2,d_`RoHU`Ro&U%4`Ro<d_`OH2`6H#_:Is`$)(Of(gi`='*jV=d_`O#'.Y-d_.Size.Y/2`$J#V<b`Vi%b7=jV`k,/7=`%c(`#K'0`,_*l`Op%ax(b7-40,`ue(FallenPartsDestroyHeight+30`(d$Part=a("`%N#,{Anchored`*y#,Size`/9,12,1,12),`%J&`st-`r4(.X
,pl,`#5*Z),Transparency=0.5,`xm&`y#-SmoothPlastic}`%J(`^3#_,w`Au*{6.5,0,1,14},{-`#1+0,6.5,12,1`#0#`#@#`#1#`BG#`%t6CanCollide`#3$`%/+1,CastShadow`c'%`&L0w[3],20,w[4]),`+5$=`'@'`+F%*`yw%`#T$1],9.5,w[2])},`#O'`RY$`,$&=`#V)`#u(`'1&+`vT-3.5,0))a`eu@zero`Y-#`*C#`$'&`-t)Part:`)k%(`)c)`IW&if ax`m'$`.2(`9P%`%6'`#>*`+e*b.`fT$On,`#.&Range`#1'Back`g?&50`dh#`19+utoR`#L#(jW)`#t(=jW`0?&jW`>)/`bo3`<'$`#i(`%L$6`a,)X`:t2j=jX`@n$X`24Dgj`kY+q,gk`1?$3,b8`+Y)bR:GetPlayer`14%if b8~=`55$b8 `$^)`LN$(b`ef%`%+%Y=`#I+`4+E`E%%`%Z%l=(jY`*9'-gj`_P2`8;#l<=`(?+`y>'gk or gl<gk`$p$`%r#=b8,g`)l$`1z.q`RA+m=gj`5-,pn`AY)`(3.
`(3%`&7&q`40#`AW*n<8`(Q)Z=bq`&q-`#4*`@IH_`)E+`U6#`'KNnot(j`A9$j_`&P%reak`&>#j_`,x&jZ`/s10,0,3`nb$4,br`)s*`%H*`8:2if br`j[9br`hK'`n<*`eXWbr`eY$br`eZ9br`e[1`#U*`e^3`H6*3`:E&`/x*`1(%`.f'`,V*0`(<cj`;x%j0 `((&pm`+c/`$w*5`%=+`YV.o(d`fQ&aQ`<j#0`(#$TextButton")or`#:+Label"`)g$aQ=d0 `IJ#`-0&`?Z#Q or`#-%`uG&`u($`s7&`u-*aQ`4p#`*,#5,d1`*,)d0`)z5(
d1`$d/or `#9*`%9&`n)$1`$x$`$_C`#P&`,E)`Cr-aQ`(;#`%X(`'-1j1(pp`GL&m=po(pp`Y>&gm`T1.`&g&gm`$l%:%s*on`'8%`EP.`#L/ff`#M,`Ei(`b[<j2`PB&gn=iR`-?#`$r#`+7%`#d3d2=gn`+-/AutoCarry`i;#`+s%3=d2`4)#d2`#T8`(5$`#D:`'r$`,)#3`V',3,d2`$l)b9`)q$6,y`)p)gn`0o6not y`ED.Z`7j+4=y`k_#`)c'`[&$[%s_]","")if(y`*G$Gui`,^)`#8%`Jq#Base`*[%j4`(3%auto`*Q1`%S%y,y`&5(AncestorWhich`$$#`mR)`)6$`$R&`.7-`#9)`,M%`$S#y`,42auto`sg$`$cQ
`$d0`$K&`#<)`&%+`$91b9=b9 or `jw(`3:&9`2y+5=b9`)V-`&A(`'W(`$)$if j5`)_,5,b9`l-Ej6(P,d3,go)if d3`W-$3`%U3`LB#3 `7Q<`#D)`R@$`3v&if P`)Z/`#i3P`Qu$=g`Zv#`qv&`,.)s=`#p%`*g)and P or P`**:`+@,`#N)`'4=or P`'p&7=j1(P`'G#7=`4_#`R+&b.`(s#Pressed~=`dO%`0V%p=fD(bs`0X'`s)$bs`%D'Object`&9%gp=fF(bs`&c&gp`H5&`$2*=`eN$`#'#`h8$j7~=go`;p%`$>#`:Y,if `%8#`#I#`$O:`$L(`#'&f6=`'w'j8)`$X%Want=j8`Qy#8`&/.Loo`%1%`U.+`#?'`Xh%`H12`&Z%q,j9`IM$
,nil `C8%`C)$`$Q)`Bs(ca,pq=j2`4q#ca`$d'ca~=j`-:%j9=ca L`3Z$ `3[%"Tombol`y5# ditemukan: "..ca:GetFullName`2P'^`H@%%.[^%.]+%.`2_#,4`&^#gq`X+%`x%%6,`$l#`)z$`()%`)/#`F:%gq`&3$`$h.Menunggu t`$q$`#@(`%$$muncul (masuk ronde dulu)...",`>R$`)*(1`#3#`'S*`9%'`B4$`'_9ka,pr`'*&k`'*%`%W'`#A#`l?$`$2*`+&&`0T%`*#'`Nm*ntiAfk(p`,D#m.afk`$*$`#.#:Disconnect()`#5#`Py*ps`#N)=h.Idled:C`#S%`%;(`08.`%K%b=gam`^##Service("VirtualUser")kb:CaptureController(`#9#lick`/L$2(`SI$2`T$$)`p[#`%g*b.espP,`#*#B`#*$D`R%%`#))`1^&t={`fs/r(kc`,9&s=bt[kc]if g`%y%`%V.gs.hl`T[(gs.bb`#2(end)`#i$`&p'`5D1kd(cb,gt,pt,pu`E$&i
=bt[cb]`D>&i`D>'i.hl.Parent`#7)bb`#7&`+c$r(cb`p8&v=a("Highlight",{Fill`^'-6,Outline`#;,,DepthMode`^>$`#l'`#;'.AlwaysOnTop,Adornee=cb},`$N'ke=a("BillboardGui",{`#Y)`ab)UDim2`px$Offset(150,34),Studs`#7$`[^,0,3,0)`$H'pu},Z`%u&w=a`=9*,{`r=(`^s-`$L.Scale(1,1),Font`%y$Font.GothamBold,Text`#^#13`#/$trok`&h-.4`#>#`s3&},ke)ai={hl=pv,bb=ke,lbl=pw}`(n$=ai`)L#`(e$Fill`#b#=g`(x&`'z%`#9*lbl`tD*`#8,=p`K5$`/0)espClear(`Qo#px in `Qk%t)do gr(px`O:,`1'4py,pz,pA`v1/255,70,70),`#>/40,`#'%`#@155,170,60`Vo&`[p#`7m#esp`<Q#`.^$`#-'D`;**kf`PU_`/$%u`/D&
`.%(g(gv`+N&h=gv`#tAor gv.Primary`dF#`#5#`>=7`mV(if k`_*$k`t<,`l7#floor((kh`^/(kf`^/2`(?#`#_%`m+$`Id#7,d4`aX<`2M%u=d4`aT*if d4`ar'u`?Q+w=ge(d4`zA$`('%(`'u%`^##w`JE*ki=bu`&j0ead`&[#`#?2`UY2ki`1q%u[bu]`:Z$kd(bu,gw`$D#py or pz,d4 .DisplayName..(b.levelOf and" Lv."`#9*(d4)or"?")or"")..(`#y$" [DOWN] "or" ")..kg(bu).."m",ki`@P+`Xo'`+/#`&$*j=`tB(`%g.Game`*^&kk=kj`)/$j`#L/`(.%`&/$`:N%`(^#8,aj`(^)kk:Ge`#X$ren`OC'aj`Bq$Model`HY(bR`$7.aj`OH#`(;+l=a`$b0`,*3aj`,*.`#_/`,*6`G&%gu[aj`(Y(aj,pA,`$f%.." "`'T#aj`'T%
kl`'U/`,#&km`1o.`AN&u[km]`8l&km`#h(`bC#`2a)`aU4`:s#.skyUrl=""`^c.B(ak)ak=(tostring(ak `**#`Cm&%s+`C^#`#3%%s+$`#3#)if ak:match("^rbxassetid://`X>,`ZK%`#S,%d+$`#J+"`#h,..`#Z3https?`$1(`(s%n,pC=gc(ak,"xiano_sky_"..pc(ak`%%#not k`Y3%L("Sky Gambar",`%x'pC`@B#`%2&k`I9$`Q#-`&u#Backup={}`7@)skyImage(pD)if `5-,aR=pB(`'Y&`$b&aR`$b3"Link g`#1# kosong / gagal dimuat"`PM&`^G(`-3#9,g`8f#`-3%K`-23gx`Ro%ky`&n%`%M)[#`#0)+1]=gx gx`@J%`Ad+`%n$nst=a`#r$,{SkyboxBk=aR,`#/$Dn`#/(Ft`#/(Lf`#/(R`#;)Up`#/#tarCount=0},K`Hy$`1.#`$@%`PB&`#2%`xT*`$e&`%#&for va,pE`&;)
`%^))do pE`%Y&K`(_1`)))`d6'as(70,"Building UI...`2E&`-0(F`OS'y={en={Info="Info",Farm="Farm",Performa="`#-&nce"`@(#ure=`A_#ure",Langit=`'?$Gerakan="Movement",`3O$=`3W%",SupportPC="PC `#1%",Emote="`#*#",Pengaturan="Settings",Bahasa="Language",Spotify="`#,%",Search="`#+$"},id`%aJ`%[:`#+$`%a)`#,%",Macro="`#*#`%n;`#.% PC`%n:`#/(`%p(`#+$`%n:Cari"}`L3%gz="id`31%cc,gA=470,250`/&%s=a("`pn#",{`H05`#[#),AnchorPoin`H/&`N8%0.5,0),`?(&`#h&`#>',0,40),`H)(`ES%`CR.10,`#&#),BorderSizePixel=0,Active`7R#},Z)s.Visible`S^%s.ZIndex=1`%R&menu`Hu#=a("UI`#.#",{`#6$0.8},s)`#=#Corner",{`#,$Radius`%=#`Je%12)},s`FH&G`#v%`IC#`#Y#lor=j,`IN-7,Thickness=1.2`#g(gB`#g$Gradi`,@#{
`#j$`#)#Sequenc`zD$`$+$`#6&Keypoint`$h%j`G?%`#B4.5,F`#D:1,j)}),`eN&`&m#},pG`$w&Sid`&a#`5e#`MB?`(x.`)e)0,0)`Me+`'$&8,1`#>#caleTyp`Ph%`#2'.Crop,`(P%0`((M`%8#)
`%E%C`%Bf130,38`%E01,-130,1,-38),`$5#`+[5210,`#'%`#L%`)Z-1`&2xC`DK&o`.m*`-d7`#a$`(3#`&M50.5`S8:`.;0`%3Uko`hf$`Q-.
for _,v`8h){{gC,"15vmq17cu"`?G&bg_side_v3"},{`)>#,"Z9dZ1LoE`#I*main`#I#})do`)c%kp,pH=gc("`@e#://cdn.imagetourls.com/uploads/tyImg/"..v[2]..".jpg",v[3])
if k`iZ%v[1].`)$#=kp`D_$L("`'9( UI`A(*H)`ej%`Dg&`$m%cd`(G4`X69`+*$0,`+D#`'Z%`Y&*`V5#"Nocturne|Xiano"`X_.Antique`XZ)9`X?+`)Y6`-.;4,`-+-`-J*22,24)},c`%x'`TE(q(pI,pJ,pK,pL,pM`4%&N`[X.`Xj$I`[,C0`%J*pK`790pJ`%F:pL`7D#`%H5pM,18`%G$`,0B1,0)},pN`)(#`%V%O`%V&`tM&`(4%X`('/`%X3`_F,`(*H`1n%34,0`()926,22`%Y$`%(%P`%(5-`%(D8`%(^62`%(Lc`7z#`-)K`2',`:o)D`%v'ox`%s'",
Placeholder`#7#gy[gz].`@E$,`#A)`%r%aP`&NC2`&N6`6h58,8,8`4f93`8:;0,44`.1812,26),`S7#TextOnFocus`<@&ce`51E8)},gD`7@&r`LY#crolling`'w?`6_0`#b$Bar`?y(0,Canvas`2R.),Automatic`#D)`'R#`#<'Size.Y`&K=76`&K;gA-86)`&7(ListLayout",{Padding`&6*`8C#r`-.&Q`1i3"`-,D`48d140,`%Y8cc-220`)/#TextXAlignme`$k&`#7,.Left`&,#`%U%R`-[C`@6;6`HU#`@61
146,1,-48),ClipsDescendants`HA%`$W'ks,kt,gE,pS={},`#&$nil`v1/u(cf)pS=cf pQ`o6$`.W$[cf]or cf`_6$v,pT`_9(ks`i((d5=(kv==cf)pT`Im'd5`hs&F=kt[kv]gF`pY.d5`e/#j`bk#P gF.bar`#h*gF.st.`HF$`#P%F`#P%`[[%cf=`Nh&`jA#.emoteLoad`=;$`?f)`#?)`<v'`&2-Q(cg`21&`Ji#`.4/`As:`.O[3`.Oc`N<+},pR`-qD5)},g`Jy&d6`8$5"`%Y8`@2428`.t*k`y?#`FL7F`-b63,16`R00`L3+6`FB2`&0-d6`=;Ikw`%.&x`.J@
`9.1`0:',14`%6;10,7)`$oG0,4)},kx`0>&U`Rc3aP`RP+4`#U*V`3M3`.o&g`.o#g`3Z4`:46aP`3WS32`QB21,-32`QB$`3OGd6)ks[cg]=gG kt`#-#{lbl=pV,bar=kw,st=pU}d6 .Mouse`+U$1Click:Connect`L0)ku(cg)end`hQ&gG`/S2ch(pW,ky,ci,cj)cj=c`1F#9`XY&ck`OBC`QH'0,`#&#`=a92`OJ,`&V%8,0,ci`2E#44 or 34`,81},pW`=AIck`KE3ky`@X^`82I`%N'5 or `)R&`#7%`&&,cj
,0,18)or`#=/`)vK`#K#Truncat`38%`#5*.AtEnd`&A#if ci`67$`&L2ci`,o?`L8+`,oU10,23`,p3cj,0`2f#`%vrend gE[#gE+1]={f=ck,t=ky:lower()}`,^%c`u^$`,^-R(pX,pY`*-3pY:upper()`*5C1`&h*F`6vJ`,Y#2`07JpX`OT)`%F'e(pZ,p_,p0,p1`37&2=ch`#;&`#8&cl`h.%`#2%m`9:7Auto`#8$`4L$`#Z#`JG@75,`#&#`CY738`%m#`kK71,0.5`kK41,-10,`ko$},p2`/p9
`8x.cm`8x&z`25;j`8q76`;,>2,2`1o3cm`:vJz`uX.kA(p3,p4)cl=p3 cm.`%./cl`Bm(`'c7kz.`%6'`#T%`%=10,2`1:)`%W-if p4`0>$pcall(p0,cl`CG'cm`7VDA(not cl,true`7b*cm,kA`.)2p(p5,p6,kB,p7,p8`+a&9`+a#`#>#`#8'd7`So1`bJ'kB`.PD`SBq2`+pb`*l660,24`Sc8p9`9BE6)},d7)d7 .`#g#Lost`(81`,o%C=tonumber(d7 `1)#)if kC`)D*
p7,kC)`g5#`#I&`'Z+`g%&`(p1gH(qa,qb,qc,qd,q`N,&qf=ch`#>&e,170`(u&8`(u1qc`YG*`1Y$`iv&"`YeX`4s+`)Cz`)Ce15`)D:`9BEqf`)lJ8)d8`)l<`)C$qd,d8`)c%`/,)d8`/)2d9(qg,qh,qi,qj`*V&D`)1#`#;$`#8&q`Ct#`MmX`cv.kD`n&4>`hmQ`;H9`)&V2`)&>6
,2`6.#D)qk`3wC`'q%i`'h#end`'U(b.sameInput(gI,kE)if not gI`.w$`(>%`<:$`VN%gI.User`#Y#`y3#`&W$`#7+.Touch`#j+kE==gI`#k#`#5'`#oA`%Z#Movement`)r)kF=`J@&`%H'z(ql,qm,aS,ea,kG,qn,qo,eb)eb=eb or((ea-aS)>=20`8_#1`G3#.05`*>%ec`*S#`#m#qo,90)ec.`@n552`*v&p`P13`2@$.format("%g",kG`7.Q`*6U`07;,`@T87`Iz#`CFBRight},ec`Bi&n`NxK70,`#&#`$z40,10,1,-1`He420,0,`No4ec`@#Icn`0O&H=(kG-aS)/`)J%`#;%I`%N:
`ZB1`0@$kH`aH#`Ap1n`ApJI`$U&J`Cn=`)07`/z#`0E6kH,`6G?3,13`%CdJ`,T&q`4OP`)F4`)E#2`lW-`bc)6)`*p)ed`J[+`El(K(q`c/&qs=math.clamp((qr-cn.Absolute`$R&.X)/`#I#max(`#C)`eh#X,1),0,`L&&aT=aS+`)x%*qs aT`$0$floor(aT/eb+0.5)*eb aT`?^(`/f..3f",aT)`)3&L=(aT`+(*kI`1$+`*X)L,1)kJ`G^(`)#*L`)#'qp`@Q$`121aT`5o&n,aT`@b)ee qq.`4*#Began`6P0aU)if aU`4jF`7I%`ls#`#XB`6;(
if e`m,%`64%`Bi#d`pR# ee=aU kK(aU`&.'.X)aU.Changed`8e1`%3-Stat`$T/`#8#.End`5z#ee==aU`$S$`*@'ee=nil`$^$`9V%end)kF+=1 m["slider"..kF]=bS`&w$`$g7kM)`%f$`p'$`:@(ee,kM)`$I#kK(kM`%c*`$J*gD:GetProperty`$6%Signal`-j$")`GV8N=gD`)M#`Ww&for vb,kO in i`sV$gE)do kO.f`rZ'(kN=="")or(kO.t:find(kN,1`Mh$~=ni`NT')as(80,"Building UI...")`=7,ar(t,on) if (t:GetAttribute("Samar") or`=<$)==on`)A/`%M$list={t}`uy#_,d`%B)`$%#`wJ)()) do`#U#[#list+1]=`Pa$b.asli`$F#=`#/) or setmetatable({},{__mode="k"})
`$D$o`$D)list`$6$`PG$s={} if o:IsA("GuiObject")`Kz%s[#ps+1]="`2k4"`@<&`#h%`3N)`&G#`#:)`=A$`$'0`Gx$`#y8Image`#c6`#@#`#d:`oQ'`$G1`#Z.`&U%p`&U)ps`&S#if `(b&`'Q)[o]`'c*[o] or {}`#G-[p]=o[p] o[p]=1 elseif`#H-`-E%`#[-`$A$`#[#`#?0`W+&end t:S`*y1`+@#`%R#`+[(tutupMenu(`+[#b.menu`%T&menu:Destroy()`#4%`05*`#p*menuTombol(t)`$(-`*0$bawah=t`7i0Y<6`E;&p=t`/y'`#6%x=p.X.`;N$+`#d(`8/$*(0.5-t.`<m).X`$?&y=p.Y`#_&(`$M#`'(#`#k-Y*(1`#i-Y)+6 or -`#N/`#K--6)
`:j%=Instance`7s#`>p%) f`_W)`<B, f`8v)`>4*92,42) f`$9*`?A&`?@'`%H(0 or 1) f`9O-`#N#p.X.`9w#,x,p.Y`#/%y) f.ZIndex=50 f.Parent=Z`(b&f`%O&`([&ikon(px,teks,aksi`'4&k`%t-`.s+k`%[54`%[$k`%+.`#F)px,0) k`dA0`#*$`Fc'15,`#&#) k`5Y#`#I,`@&$1,1`#B&`$a#20 k`JD#`JN3`#M%=teks k`&K'1 k`&K&f `%p,`Bt(k).`Uo61`%H#Activat`;23 aksi`-:#`,f*end`.3$`'R#0,`6W6and "\240\159\145\129" or`#9*53\136",`$C)`7g(not `$,5`$U$`$Q$5`$R0Locked`$S18\147`$S.`#9#`$S,`1/.`#w%`$d3`$;&`$e%task.delay(4`#y*`1L'==f`1O&`''-`'+(`+G%P`Rv0co(ef,qt`EA&V,kQ,cp,aW,kR`ca/J(qu`=D&S=ef:FindFirstChildOfClass`6_*if kS`$q$kS.Thickness=qu`&t#3.5`.[#.5`4c(f`D8<X`B(#X`CD,~`D8?and`#YD`WQ0`9:%aV`#9/`&S)=aX,aX`.q',e`1-(,`CC$kR=os.clock`A5'T=aX `(_#
`(a$0.45`(d)`$E#==kT`%9#not aW`$T$aW`Em$gJ(`A(#`6z+ef`A2(X`Ev=`&8)`EvA`$^%`$Q$V`8X#gJ(`AJ$`^*%aW`#M#`%h(-kR<0.45`k=*q`dl#`FQ*)kP`FM%float"..kP`FLB`JJ#`$F#V or`#-#`FS*aV,kU)or ef`-:5`CR4gK=k`Ik(-kQ`a?#K.Magnitude>20`-I6`&-,`#X+3`&*%`(9.`*4&`(X%`)f)`ND*c`7r(`#.#`;(%gK.X,c`8*(`#.#`#?(Y`I=+b.home={}`dL*t`=^%,v,off`00#v~=t`HR&`$f$if of`0?%`(@$`#O#`$#$`?B-v`#J$`=s(=`$F$[t]`3i)`)_$`2G7`#B%`A%'`J7'v`kE2cq(qv,qw,qx,qy,q`zt&eg`V^4qv`c%C3`ph=dV`Y&6`$Y#)`Z1+qz or `Z7=qy,`8u#e`)H#,Auto`%3$`$@#`p3%`&/&`ve%Z)`'/%eg]=qy `p)D10)},eg`X@&A=`#Z#`4:%,{`$>$F,`45(1.5`#T(
qB`#T%cale",{`#+#=1`#E#`,z&g,qB,qA`(+2kV(kW,kX,gL)kW`Ay6gL kW`ri%`#:,if kX`60%X.`#A.`)[&`3=%Y,gM`&b%nil`#9%cr,qC,vc=cq("Infinite Slide\n[OFF]",120,48,`YE/`(2&)cr`*k'`^O4Z(bv`'2&D=i9(bv)if qD=`#T%`/q$v`Ut&nd kY=bv cr`@-$`$l0"..(bv and"ON"or"OFF").."]"cr`B-0`#N$ `hu.40,110,140)or dV`1c#M`$_$gM(bv`-S%`&r&co(cr`6u)kZ(not k`03#`%[%gN,gO`'80s,qE,qF`'8#AUTO JUMP`'3(1`'3*`,<$85`_5$5,0`a:&`<b(P(ct)gN=ct oy(ct)cs`&O%`$+*"..(ct`&J4s`&J0`#N$`&JDO`&J%O(c`1D&`&J*s`&J)gP`&J#gN`&J)k_,gQ`&J/eh,qG,vd`&J(CARRY`&K=
`&L#7`&K1k0(cu)k_=cu o7(cu)eh`&K*`$,&`&L#`?k#`&L/eh`&L1`@>$`&LCQ`&L%Q(cu`&L0eh`)v*0`)v$_`&L)bw,qH,k1`&6#LAG SWITCH",130,62`&/,`)V#,0),`330))k1`Rw(k1`=:#bw`Jg(17 bw`Kl6`%_(8,8,8)b.lagBtn=bw co(bw`%?)`@O#spawn(`#J#Switch`%L)aY,qI,qJ`%L#XI",52,5`%C+1,-40,`sg#)aY`$u)5`<u&R=a`Yd+`pZ*`n--`j^41,1),`#.#`hL#`8-#`#2'.Crop,`$-#="",`MS%2},aY`p9C`6,%gR`&1*`e;/2,qK=gc(o8,"xiano_logo_v2`Gg$2`)a%R.`$W$k2 `&0%=""aY`TU8else L("Logo UI",to`lt$(qK),5`>8'`*1%usy`-Y$`JU%wingL,wingR`SX.animate(open)
if`#c#`BL'6`GM.
`$*#true`#O#.naga`Ab&naga`AZ$`$3%TS=game:GetService("Tween`#1%"`Wk'`$^&tw(o,t,props,style,dir)
TS:Cre`$y#,`#h#Info`'j#t`#J$ or `(n#EasingStyle.Quint,di`fM#`#A)Dire`$>#.Out)`$<$):Play()
`%8(size,pos=s`VG#,s`A%'`#D%W,H=s`[b#`Bt%*menu`*C#`C8%`#A#`C:&`#A.`#l%box`yR*`y?Ipos+`@$00,H/2`yE7W,H)`x48`@%*`ZL'},Z`(#&s`>9#`>L1open`[h$.1`P0$},box`#[&clip`%a*`.=9`$m7Clips`lV)`$w/`$>)`)y'half(n,y`b*(`$T)`2B?10,`#&#),BorderSizePixel=0`$_5`Ii.`?2),y`'g,`2>$`xL$1)`%B*clip`%*&im`Fq#`2@D`$L2`);'-n*`)>?`0l$b.splash`Y9#"`3&=`%1)f)
`/Q%f,img`,t)top,topImg=`'d#0,`)V(`gC#0.55`%o&bottom,bot`#S'1`#S)`W=&0`#T'tit`*i$`p7(`J?%"Nocturne|Xiano"`JM.Antique`JJ)8`JJ,`#<#`Gm#`':+0.5`+$8`F[/`70;`&g&3`(u,lin`%L#`/>Q`FZ7`(x60,2`-I*`,3-`fv(`,,1`%7&4`%7&`/C#Gradient",{`&-+NumberSeque`fo&{`#7,Keyp`m7#`9I%),`#C:`>2#`#E:1,1)})},line`/*'lash`0bO`&99`)-6`&R85`(i,`1+'wings(show,t`9e#not`:=$`9_/tw(`:V$t,{`W520,show`,X#1`qT#11`0=$0`.e%`%&+`#O'`p*$},`8y/Back)`$D&R`$D61`$D(-`$E$-`$Ff`/t(ok,err=`X5$`?W(
if `/J#then
s`OD-aY`#4,
tw(`7J#,`d(#`Ro(`%s8`06#,0.6`0,$`/5,`/j(38}`jq%wait`IP#`#e#line,0.3`*>,`&W#.2`Fj#2)`#_-22)
`+'#`AD60.35
tw(`#H#,0.35`5D8}`&F#`)s(
`#.#`_t3`Iz$`(-$`#U$`C1$`#w,`#g#R`#g31,`(r)`#h#`Cv%`#h-end`($)`B,#`'8)2`'811}`&tE0`&t#w(top`$V#`+(/`9p*`6Q$`(z1Quart`#:*`Ai(InOut`$1#`7-%`$4?`70#`$3T`):*5)`'I#s`fE#`4T#`#C+3)
else`#G%`Ql$`#9#`&1'3`$y=`&b&`%Q'`#T?.5`#V#itle`La(38`(G*35`,_2`+o-4)`.5.`%w,`$h#`.3&3`.3'0.15`.65`'&6)
for _,o in ipairs({top,`%q$}) do`Hi$`-'>`3b#`#s4Img`=E%`#v/`,41`#q%`&X*`,'6`(l*7`2D$`x?#box`SB(`&r)`>j$`2+(not`2T#`LR$`'8$`6@%ok`6=$warn("[`MN#si]",err`$r$`3_(`[D(S`SU+`N.%`zG#`$S')`%V#`Po2`Cn(,why=gc("https://cdn.imagetourls.com/uploads/tyImg/68vutcih.jpg"`QP&`C@$_v1"`1u#img`O)&`#=$=img`Q/'Gambar A`%f$`Q6)why),5`%q')
;`%.0`&'(ifToSheet(d, maxSid`<G'yield = (task`7p#`(=') or`#l'`Pq%if d:sub(1,3) ~= "GIF"`r*%rror("bukan file GIF"`QQ*`$d'u16(p)`W<%a, c = d:byte(p, p+1)`<%&a + c*256`#m2be32(n`#O'`&A$.char(math.floor(n/16777216)%256, `#?+6553`#<325`#:&n%256`%A*crcT = {}`-/#n = 0, 255 do`#E& = n`-M$ = 1, 8 do
if c%2 == 1`&W$c = bit32.bxor(3988292384`$Z+c/2))`):$c =`#=.`+x'crcT[n] = c`,02chunk(kind, data`Pl'`'N$kind..data, 4294967295`%<#i`%<$#s do
`%,-`$C#`#3*`&W$s`(G$i))]`%D.56)`+y$ % 200000 == `yr%`*b#`*<%end`L9&`(f##`%/#..s..`#3#`$w( - c`?b*`%p'png(w, h, raw`%m&z,`%K#{"\120\1"}, 1
while i <= #raw`(D(part = raw`+v#i, i+65534)
i = i + #part`#R%n =`#3%z[#z+1] =`*k+i >`$/$`D+# or 0`*1%`*O1, (65535-n`*t0`#='`&y$..`$C#`&((`-'%1, 0`(?#k`(?%`%V%a = (a +`%R#`(&#k)) % 65521`(b#(c + a`#7(if k`(-B`%t(`'x#c*`-3#`#r#`(I&"\137PNG\r\n\26\n"..`*r$"IHDR",`#a$w)`(g%h).."\8\6\0\0\0")`#R(DAT", table.concat(z)`#C)END", ""`)D4alet`0F$n`R8'`.U(i`.U$n-1`8M#[i]`1$#sub(p+i*3, `#*#+2`$p#255"`&)#`%a%`'^*`1/(locks(`K9'`$<%`*N$true`*I(n`2<)`KK'n`e6#`'M)`$;&`&%*t)`2o#`:4$[#t`'_$`%2&1, p+n)
p = p+n+`Cr$`%%1lzw(`/7$mi`&C'out, coun`%3$, 0`,N&re, suf, first, stack`#H%`#'(`_U'ear = 2^mi`2P$`'<%`#<#`'@$`#n#`'D$i`3P)`e2# nextc, prev = min+1`#c%+2, nil`X:&uf, bits, p`$0$0`.n(`'@&`#1$bits <`$.#`'U(byte =`2Y#`'[.`#>#`'T*out`in%f = buf +`#H$* 2^bits
`$1#`2k#s + 8`'S$ + `'S$`kJ&dth`&?#siz`fn&code`5$,buf %`#P$)`$@%`#A-/`#A'`$D)-`%Y#`6a#`#y#=`'Z%`Nz$`'*Eelse`#h.+`7R$`,$&out`#J&not`#s$`#C#`)d&`#+$+ 1
out[`#1#`7:#ode
`$I%`#/#`Gd#`?a%ncode,`,@#`#-$0`%B'>=`%1$`'c$n = 1`*R$[`,##`)t$prev]`&s&`$3#end`)#%`#l$`&2%do`#i#n +`#m'`9.#suf[code`#k*`#4%end
`#W'
`#W)`%?#`+_&n, 1, `+[$`&./ `&.+`#i$i`$($if`%X%< 409`q6$
pre[`#9#]`-K#`#/'`%i$`#1$`%e%,`&U%`&,)
`#w$`&^&+ `4d#`#8%`*O&`7&#`#,#< 1`tb%`#2#=`#*$+ `09$end`(0&`'x$`0''`+T(W, H, flags =`A0#7),`#+#9),`1k&11`0<&p, gct = 14`*F$if`#c%>= 128`&($`2T(2^(`#B#%8 + 1)
`#c$`4d,`-A&n*3`r3*cal`-/'min(1`DU' /`#9%ax(W, H)`47'w, `.##`#B'`#X#`-R'W*`$$#))`#9%`#E0H`#E&`#x%empty = "`7g$\0"`$p&tore`5Q$`3x-remove`M2((p`oK'`)f#, n, seen`4*&`3U)`8/(ush(i`1S#seen[i]`a^/`#;&=`2Z#`#g%r, gr, bl, al = px[i]`(?%, 4`#w#al`7*$or (r <= 28`)z#g`#0*bl`#0$)`.8(`-J/`5*$`OW&x`=M$tw do`%9$x)`#+$(th-1)*tw + x`P3(y`5$$th`-K$`#N#y`#I$1`#_%`#2%tw`#Y$`/<$n > 0`56(i`-k'n]`.l%- 1
`%v# =`(<$`#N%x = (i-1) % tw
if x`#r#`%^#`'B$-1`K/'x < tw-`GE%`#B$+`#B(i > tw`#b+`$y&`#A#+ tw <= tw*th`#j+`#J&`&-&`FO%`#L$`%Q'`(E'`(A/3`(A#`((#6`(4)`#/$`(3$`0b$`#[$`&)&`$B'`Jg)anvas`?4,1, W*H`24#`#A#`#h.`+%%rames, delay, trans, disposal, tot`*Q#`:^$nil`#+#`<q&minX`=C#Y`.Q#X`#)#Y =`.>%, -`3g#`(n%p`G0#d`%X#`$F$`3E#`;;)`?p.b == 33`0c$`PQ#`#@$+1)`2r#49`1&*f`#e)+3)
`%?&`:>,f/4) % 8
`%o#`2U%p+4)
`%y# = f`N#&and`#w(6`R;#`9z#`&e'_, np =`BR'+2`2/$np`9x&`%;#44`$x*x, y, `Jm$f`$N'1`4-%p+3`#-'5`#-'7`4C(p+9`B8&1`AM'`%a#gct`4F#`4B9`4>&`#T$`4>Bmi`DZ,`#9$`C>$`%x,1`%x'`.M%dx =`Co4row`+)%if`'n,6`'o#`RO)`_E% pass`_I*{0,8},{4`#)#2,4},{1,2}`_S#`#W#r`%Z#ss[1], h-1`#i$[2] do`$O#[#rows`FD$r`-&1save`Ww$`)p'= `*^$`#?$`%;# `-A0`#@#`-@$`-L(end`2Z'`#R%`8='#idx, w*h`%6#`$L$`:q#dx[i]
if v ~=`-q$`(P*r`+U,`1v#/w)
r =`%[$r+1] or r`/O&x, cy = x +`2m$%w, y + r`@r#x < W`+u#cy < H`W(%`%>$cy*W + cx + `&Y#pal[v`$.#`0m6px`0i(`9U#`5Q(`'4&y`%=,ty*H/th`g6$tx`#V%w`6/%x[t`5w&`$T'`$o%s`$o$`#q*x*W/tw)`#L$`V)(`:W1`$q2`$O1
if`$R1`,A$4)`6W'
if tx <`2G#`&j$`#-#= tx`6,&tx >`2[#`#C%ax`#C-y`#f$Y`#f'`3*#`'4$`#C$`#f#`#C&`3J%`'T,`*@#`3<$=`3E&+ 1
`4S&`#+$+ (`23$>`1s&`#1#or 10)
`>M#[`#c$`(r#x
`Tv%`,A.`CE$`&^#`*4#y`+_)H, y+h)`')(cx = x`#E)W, x+w`#E$`*B7`*8-`36$`-_$`J0$`82&`.8$`R,#`7Q, =`7D%`J,$break`&P'if`&J&`S7(`f^%GIF tidak punya`#K$`ff%`1A#xX <`#W&`8A7`8s$tw-1`*8%`:C)w, c`Cz$xX-minX+`DX$Y-minY+1`BT'ep`,Y&ceil(`%+$/24`Fc'i`SN%`[&*`:k&`#e#do`#H#[#pick`_(&ore[k`,N$`_O*ick`PY'ls`Ep2min(n`#/%`$c#`#-#sqrt(n*ch/cw))`Ee'`5#%`#P(n/cols`l='it`sq#`Gc-1024/(cols*cw)`#3&rows*ch`$*'fw, f`Gi'`eL%w*`#z&`G_&`#<%h`#<(`#f%lin`,P#`&a%r`(+$rows`+3(`/L%f`1B1inY`0S,y*ch/fh`$-*, l`Gc$"\0`eT$`,3#`X)%ol`$8%`2i)`(##r*`'L#+ `N'#]`F,'0, f`0p%`$&$le`PU$line[le`Ff#px`.R#px[s`16%`0c#`%$+x*cw/f`2T&`4P&`4L(ines[#`#*#`)U$`^J+line`b;$`/B&`8s)hee`M_#ng`(;$fw`'#$*fh`c>-`$-#)`dV'`#_#`KA#`1%#/`+g%100*step`&T$,`(s%`$@*izeP`Og$3`>M&`_Y(oadWing(id`,V'refix=`u,%wing_v3_"..i`>0'eta=`#J$..".txt"`[3&isfile(meta`K>$`>M)=jH`viJ`$@#..".gif`vT$not`#o#`0^+gagal download GIF `#_#`r+*`&b$n,d,`&H#w,h=`v<*ata,260)
write`%:#`%W(png",`#g#`#C*meta,`((+{`$-*}," ")`(u*v=`sT&um in read`&O(:gmatch("[%d%.]+") do v[#v+1]=tonumber(num`%P+et={n=v[1],d=v[2]`$O#=v[3],w=v[4],h=v[5],`':#=getcustomasset`%a-)}
pcall`yu) game:GetService("ContentProvider"):PreloadAsync({set`(Q$}`$z#`+8(e`j23fit(img,set`*O&height=(gA+20)*`+9%/10`+7&`cK#=`#J$*set.w/set.h`0)'mit=160`#a+if`#[$>`#B#`)i$`#4#,`$>%`#;#,`#)#`$##h`$##w`7P$mg.Size=UDim2 .fromOffset(`#j*`n23animate`-5$`%f&task.spawn`'<)`#_%k=0`h_&`P,$img.Parent do`#a$wait`6+$max(set.d,0.03))
k=(k+1)%set.`?Q#s.Visibl`i#%img.ImageRect`%>$=Vector2 .new((k`#b#`6Z#`'.$,`2A)k`&;#`#@(h`S&(`(l#`<9#`%W9ok,err=`*9.`.Z%(`-2'`%v#`,J&`&+$`0,#`SK$`+B+`XU%`/6%executor`<w%support fil`<x&`)L%eft,r`(x$`2,&"IH6jEl0B"),`#8(MNMMekjV`0V(b`Th%`[A)`(s-wing(anchorX,x`+Z*img=a("`'R#Label",{`EW(Transparency=1,A`#h#Poin`'w-`$)&0.5),Position`*r&new(x,x==0`z8$6 or -16,0.5,0),`)$;`#B)`+q#`#@+`)4$`(u$`#K$=`.p',ZIndex=-1},s)
`.V+`&M%img`)F#wingL,wingR=`&N#1,0,left)`#8#(0,1`'m$`=K'`cj(fresh`)w'v=s`-n#.Y.`%F$>6`%q$`'y#.wingsOff`$@$`,/&=v`'r#R`#3(`$g#b.showWings=`*m'v)`#m)=not v`$S(`rk$.siz`.^#`#Z,`0P%=v`1e#`%o$`%_#`#3'R`%a%`e/$:GetPropertyChangedSignal("Size"):Connect(`$N%)
`&2(`08*`$9)`#;/`$A&`.)$`+J%ok`28%arn("[sayap]",err) L("Sayap",tostring(err),6`.w'`#r$()
co(aY,
gS)as(88,"Building UI...")do aY.`+),`*'#1,-85,0,80`i6'ayap=Instance`#H#`,Y*)`#D$.Name=`$r$Tombol"`#<%`-#6`#B%`-)1`$2#`,G#.5`$-&`D<#Type=Enum`#2(.Fit`#F%`+s%0`#2%`4&$=Z`GR&incin`%A-F`J[%`#@$`%$8`#C%`%%?`#K%`''-from`%*#`#L/`7I(`'L%10,1,10`#p(`%>$aY
`%2,UICorner",`#L$).`#3$Radius`#y#`#x%`(B'garis`&$-UIStroke")`#B$.Color=`#)#3`$d&,1`#A&Thickness=2.5`#7%`$s%`$U$`;B&arna`$9/Gradient")`#D$`$;*Seque`#O&`$M/,`#5)0,0,0)`#i&`'z+N`?t#`#q+{`#7,Keypoint`#p&),`#C:.5,1`#E;1,0)}`$Y&`&-%`&:#
m.`,_$bc.RenderStepped`/c'`@[)`&X$t=os.clock(`#x&Rota`)o#(t*180)%360`#Q%k=qI`,+$`+l%`#O*9`#N%`,.%`*_&`.p)`-&&`*O(`>w)142*k,82*k`-N&`3s&aY`=B'`4W&aY:GetAttribute("Samar`:b$`?45`%<%`<U5`#A%hex=[[
89504e470d0a1a0a0`#$$d49484452`#2$c8`#+$740804`#/$6a59b51b`#0#e734944415478daed9d2b781bc9b3c57ffb20036be1c0a282
4505fb42435d18a8850b6db8cb647897ad68e050c3a662ffa262b7e8b05b74582e98966cc7ce6e6c6f1ef637275f5e4e148dea74bd4e577760c18205
0b162c58b0`#6&`#5@af889f1613006c4dfbe3f83d3cc98f0b19b0dd7841be8f67590801f603aa8b19be2f
ececfb788e1f162aee9052424312f15abfd533fcbcd0708bba714bcc35bedd332c84dc23042943a9f90d095992fa5dfc2268645cfb42c87782fc01f9
b6f5ef92d41f60b35397b8fa465eb274ea0f30fd7514ba8bee108b2dbe1394ffe53f6577b9592cf1fd84adffe33f65f72d9ac525643d8af5a549a5e3
dd54bfb2e4b854598f62ff8b50b4162fbbb278`%%#1e3ae4077a3b0918beeebf9c933cbdeada59083bf654af4c326839ae2ea129282e4d38ae18da5
3c55157b761fb2b51481dcffed23ee2c05525286fdab63e4835192f48ccc0445929490942485bf27676b0922ff609f7fb531dc16444032c9fdbd75b0
2b29e76f0012fffd2a9de483a0180491192499080982a4ce1ff0410bb93504c984a7d3f1c24e7d6b988a481249929229109a128222a28620c0f52faf
9390f92741c24293449ac713e4ec2d21a94866d29802e6bf98cfd1c45e289d5c5aaa989a6a66a613a488cc3fd01e3d017f95128d7cc8bb3905095250
48e6d090993993949a0a22644648cab305ca171bead2b0dca49918421224491024f1afbdcbf741c919394b90921a1a88aa08e9b8684a15177fbe12f6
c2fd909da5550d340524e7884b365292c0c9d72ca2501f7b7e01304ccc4483140709a026a2aa5c2acff49117addd5da9e62662183e2f160cc5500421
7192e0fad57ac8f6030c7728d1f609150512c781c0118492929141a6b88684e6d5d74bea97c5cd0db5b44cf5792f7aa6227052554d45497e79d512ff
e587c01b05da16da4c41c50940d8a48b0382a22941669299991616bffa1727e4b2b885212a2ae0e202825150c8ac51891031333593d74dc8ee83dc8b
558568749c32266c13f672fb773425354887`4G#5af3fbb3d7c620ed9594ad5c1d48ace2e1b32af8c82a1042109795de132dca3c4ab17b11d69a149
d892ec2958cbed73d9e25252ce812d094911b1b0449c9a221b33bffa2c527e7a0a19ba763baeb958afa40ff1eed04d9dd053723`'d#4250a9d0a957
87c3e8c77517bdbf7fcd74c4ef95232b94c4f88d64005680d071248109ed266ee5ae8e8eecb2efe9433bed53bd1ffb75ff4e6afc4b1eb22b6e7b1544
54545c9da475b1888bab46712a81a2ca669757035c9ac8f57fbd6eff881fe443e26c80042a4e5230726e479aa7187ea72a560a021a12a959d2d3352c
62631ad7c38b08d9596ad85e434c4a22ae7b39bde1b9c815341a1dd65adb4b035129ec5f7bc89a9378c550ae185a4ab7bb7d16d102f60ca3cce19c14
c4d3b284e1540dc48a997f9a947f48b8971bd7b034151309c735cf19a3a904048953490c0134a5462553a458f9f597d74e887e10022828954410046d
c4c4b963d1ac84288650dbd7a5f99560a109105ad15aaaf8e37dcacf7f1fa8f69b28c6861427742e6c0d4301690de0a9fd9b574541880c41cd286f61
4e605e68733d75d9127c9014ca7d1ff1421425181ef937aa0a9205c4883248914b1ea3e46f09a9962aa244eb57b5b57dd9eaefd377a500daea8c14ca
9c62ee3af5eb86410bc8ce80b7df0b7a3ec520a44acedb8bdbe619f3379a1`8?#3dc2068bbd54db3cd5432ecba04560682eaa2d24d1fad439995522
0503a1794e927a52b3de0236671908928a11049708c9a605ee245a38bfcd23d60899c5a393ca977896d86495d49d3dece47ffeb468584d4573c859a3
daa22403ded6c5bc5a12098dcc64d89c6493725e4d8f39efebc`5v#501ca80c6c622383245b84a45291964395cd399648b3c2adb277f2251764e349
e86343dd9f24242dd570099196c283818a35439fdd5552676a144bcf9094f9f1833d6fc149b2555173b286aa1b2f120ac93515255bc91bcd17da1e50
b3909c83f9c91c6e9aea9590cf26646783a8a4860a`69#a2a9b4ded4d58032105d1f3db9556a96f290c80c5dbc8220914c0e7e5a89b2491813d8524
d1962d84d252febe195fe646200524ce59d6751322a1bbf271fffed3e3e1ea58d2d65a95ae6f45ed11b8a06fbf123a3a3aa063a2e3829111e944c6ae
5271747ed4f1f8eafb107e87893517ec098c9e43378975ca1ea1c759614c04b0a66bc1fad8ac63f464c6c041c66e9a8d9664b7ca6e72e927f7cff110
f352d42545cf15958665ea2079523c537cd`1q#07acd5e4f38f95608731d85bf00fa3b06df9735ef5ceb6e505c7d8b464be21a840610378d3c10a90
396f9594e21b4748093547bc5cc67de1f1a7c7ba8f9bd259a7876e566b840bb79b551cfb1b9d1056ac5985beef6fba513bd1b1ad8ec2c438eb384c48
328a74f81faf9d8ebf7edff28ee44f129a2ff4bce34832d19f777e04e5c044b668124c2779a5932e9371a4eb74955d3091bde6aa3b74d9fdc65d85eb
114264e31b53a74308262ec26e185dabd1cdc299d2c758a78eae57d1b98a1899303a004656717118a7aa17dcbc7a42fee7f79e91ca08183dd051486e
583121c091a06722e810bae63beb966b277aba1ee954fb6e257dd78d3355a2638ff7d3b4bd33b0fad3237b1d6b29c9c87aeebf73753c76b93e94a983
399a16fa49ba4e652deb8e55a363e4c844d263b1aec7ced753f7163ce4f0fb910`;'#fa56d2afe99ac8a8082342475099507a46121831d7b1ebfb39
5ea0bdac7a13edba1e616424bb94f5487ad7a71f3f41c8ce6e2e647dd11f58317144295d555f593f9eab86c29a51a447279d98e8583167abd9998dce
470ec564cdc8f1d51332fdde7341e548347d575aae0884153d7043d0b5d2786462a2673dc9a4bdd231224c08131dc2440f4c4c8cddc47a8c2ea7dfce
3ef2f37d3abc8499d0da2061d39274b061df24f7b908169173973aaf143f353f2932988912f9167a75654b01f654bca5ee396f80376b9c24f759660c
4041a37522d95ea167c1de10069`;<$325e5d12a2bd4cd44192838d944036d6acc868ab496cf1b35b4919f53ad3eff4e2445d01027ebab27645e90
b382356f3bc459a700c9904439094734aab2a9e06d2ead8994277b0a3a576212aa9112fa08213b1b0cd17409c0488c7d1b5c18a84d563c2933e08f8e
f8241`83#5ab3ca1bf010c1d32334459b04cf59b1d224536663cfbbedda16e56991ca99a4da8625bc358b3637dba220f9182161a19648c82ca3739e
499a83d11c41332434e789ca9490b0d44738413203097dfd725646389146f19c85243d2fca3c7dda7310029090b0992992d4381b3cceda9636913604
44424e42e3cfb75b51838958544d111c052ad268999d53437d0e44e79649b06a5e521e5958c571dd5c0eaf7aea64f3177b8944d31cc2dc42ecbc4525
4d3051749e2740dd5cbd4dd036612b3434352c85964ddae26e428a469cb3c8cfe774aea925618e66d95a9ad3bf2b39bf110f8f0bd75d51afdbdb2888
20ca56a`E+#c4eb7691e1d77b4d62711bb65515658350a56d04e20c28e6ba577f3889b533d4354a58b462289a0206894ac447`?h#62335dce63fd0
160bb3292936a8e727e6f0aeea2e0db6a9734928624d018d901a6fea50cfaff532370cdb79143edaa79dc5943658e08f0`6g#390e`4I#b9b687292
b39997bc480a27425a1fd25f446fd94f37eb4904a543502a1392eb9b8b81c31f87c3278f75d5713d69f632f5f3eb26def39e1b1874f873e04de13096
4939f6a324231d4ad001132befdee7e1fde1d3afade1872d633ff64232d10141473f4e3111873b8474efe8cae87a5cc3aab5ff7040b20cebf7ff7cfb
878f6592d15747093a262a13e6e5e6fa8dd13153b2c94942fb2e317a2a23c114e5bdd6fde11f5fed5bc63efa59f3eb08e8fa98c69cc6039c4fe1c6ec
364a9ba998376705ab365cd5cf99e3be7609bdd374489af346ef42b8f2e2ea794eea00a57ef62104dfece75`WE#d47eda50fcf1643e8d68edc9bcf9
180456cb70f5d99ddd559d6f`Ng#501f25636d51fed163538f7eb8286fae75aeadac5cb2071bba93b67dffb84a0cca5979c475e346cb87a52c891b9
a76c45b27cd36b8ebeb08f548df904dbfc81ad3e251a5cb978a992715efeb757109d2f0ec83bfe311bd40679b241d5c9681b586fd83fdaa`$k%a7
6ef5fa491ad175d541`Hp#7e91e1022e8298334ff487bf21545576eae91a7b790374d889cfa088952af9e5cbc5c571ba4d9ea6e5b7d8710cee26002
eacfb9e8ee6ab04a0690926ff8e6d5f9fcfd9c41accab342b386f93990c847491dc9f381de009e76c8e4dedb54ab914948e8d7be27e42b42c3902050
377fde2ec355b52a7ebfc67ae4f2995623c5734bd6eb5a06ad0952375176f626fda30cc50d3ca56e06fcb9c58bc43c2a77f756c1937492227ae78483
ba3c3b255f0f979051528752f2f191e2d78ccbcd50bc48aaababf3925a32355b6f901f114226b784bcb446ba1e2e3`90#c42574cbfe0d51b2b541a1
540d0d5e7833e3bcd79172de36b925442255cf5da3e44b0ba4eb4add19f20247fb5e3b4234adea13cfd67eaa45dc1981893c2044a3a6a649bd97495e
2a30bcc5fc511dff17b7a5dbed3c0f92ba0619dcd9d2c8b7ddd57d3fdda5c47c7244ee13725d2d22c1161b7df57e1f843ce7ec73d96b9ee167425264
31d6572304324f67457ebcdb3746ce43f72c6c7c454aa41d7bfa88905f`8p#ca2a72bd3167c05882049a49c670a7f`#p$cea247b97333da82afe0
2088`60#3f0c7bb65aad532780a42bcbc1559f0592e924814bf558b`$##f39942ad5d3085d3ce4ebe4f44487bb5bdf1f4dbfd7e33b099914ba38d6
c5605f1add6aead67e7d73fb9587578d7b19a881eb6ef9df01be302e2dc5e2fee1e80707760ee3057d8e84d26dc73a2e66fb7258ad3af4f887ff2d21
50c735ab71ea8ed24def78db946ccdc76ff7ded1f5e39f1f297e8f1e8b3e8c87e3bb2ebb10a6e3f12d13e2df70b9e9aacbf70f04d84fde287738be63
`ML#ec497fffae70b60634ccac3f1dc1ffe3ee98426fad1cdee0bbe24fef1ecc6b6e4b32e955f`zkH
`#H6`%Z#e1f3e06d943269c05140`#$%49454e44ae426082]] writefile("nocturne_sayap_bw.png",(hex:gsub("%s","")`#1%..",function(c) return string.char(tonumber(c,16)) end))) `$/#.Image=getcustomasset`$T6`#a$ if not ok then L("Sayap",to`$E$(err),5`#R#`#V#
local suara,mulai=nil,0
task.spawn(`%>') `#Q$ok,err=pcall`#A0f=`$v(naga.mp3"`$l&is`&t#f)`$s$`#U$d=jH("https://www.myinstants.com/media/sounds/ender-dragon`$*#) assert(d and (d:sub(1,3)=="ID3" or d:byte(1)==255),"gagal download`&&$")`(n)f,d`&L#`&G&n=I`$e#ce.new("Sound") sn.Name="N`%r%Naga" sn.`#E#Id`(>.f`#W#Volume=0.01 sn.Parent=game:GetService`$4%`#1%") b.sndNaga=sn `'P/`#d/ContentProvider"):PreloadAsync({sn}`)c$
sn:Play`(@'t0=os.clock() while `#4(-t0<3`'=#sn.PlaybackLoudness<15 do `)j#wait(`*?$if`#P2>=15`)1$`*N$math.max(0,sn.TimePosition-0.0`+5%sn:Stop(`&p,7`(?$=sn`,47uara `'r#`,99b.nagaOff=`'*)if`'K(`#v$`'M/`#C':Destroy`%u$`(/*nil`$6&`$5%`$2-`%;#`$.5`#?#`%u'`#0#`(-%`#0#`&Q+=`&u#`$M$end`#s0aY.Rota`#O#0`)a0Tween`*G':Create(aY,`#<#Info`,+#0.8,Enum.EasingStyle.Quint),{`$.'360})`%%&`$d&
end do`*?%kd=Q("Credit")R(kd,"Discord `-)& Script")d9`#C#Salin Link `#N%`3D))`$&$link=`0-'d`#J$.gg/hJRZz8y9m`0p#setclipboard`'M*`#;*,link) L(`$j&","`$K* disalin",4) else`#N+link,10`*7',"`$[3`%w%`&-&ch`#2#by xiano`#4*moon`#3*novar`#E+hnceut")end ;`(y(hal)
R(hal,"Statistik Player Evade"`5@&kartu=a("TextLabel",{Text="...",Rich`#2#true,Font=`)3#Font.GothamBold,TextSize=12`#/#Color3=j,Background`#6%`#*$.fromRGB(20,`#&#)`#M)Transparency=0.25,BorderSizePixel=0,`$;#UDim2`*z#1,-8,0,0),Automatic`#E#`%&#`#6+.Y`$r#Wrapped`%Q$TextXAlignme`%[&`#7,.Left},`')#a("UICorner",{`#,$Radius`$b#`,_$,8)},`'-#) `#T#Padding",{`#-%Top`#S*6),`#<%Bottom`#?4Left`#=*10`#>'Righ`#?.`$Q&`(k%`)G& streak(p`55&v=p:GetAttribute("S`#E#"`10#v=`1T#`:P)ls=p:FindFirstChild("leaderstats"`;w'=ls`5r#ls`#S/`$1'v=o`#G#o.Value`,j#`?#%`$I%and "-`:j#`4T'v`:<*`%S)atus`%S(g=workspace`$O/Game`%#'f=g`$5#g`#J/`,b$`%M(c=p.Character if f`&?$c=f`#b.p`;g#`8H'not c`#P$`%Y%'<font color="#9`#$#">MENU</font>'`#c&c`'t-Downed"`??%`#v4ff6666">DOWN`#v+`#R477ff88">ALIVE`#S*`AZ5`;c$b6 do`6T0`3u&st=bR:Get`&o%`#>'baris={`'/&: "..#list}
for _,p in ipairs(list)`5z(nama=p.DisplayName`Ep%[<>&]`F)#`$.$[#`#*#+1]=nama..(p==h`)y$ (kamu)`*'#"").."\n   "..`)n'.."  |  Lv."..`*L'b.levelOf(p)`#d#?`#e#`#N#`+R$`#l$`-7&end
`-[#`0)#=table.concat(`$q#,"\n`Fk&`?.(1`=5)`+g%RS`Ar0Ru`:I(`#J%panel`CR-Fr`+n$`#?#.`2l)fromOffset(330,300`#H&AnchorPoint=Vector`3B$0.5,0.5`#J&`<m'`#v(Scale`#K.`56>15,`#&#`#S0`5<-15`#E%Visible=false`#7%ZIndex=20`$o&`ER$Z`/R.teks(induk,isi,x,y,w,t,warna,rata`+?'`&p-`8V() `$v71 `&</new(x,4,0,y) `'Q+new(w`7B$t) l`94#`9>3 l`)j#`9@$3`#1%`&t%`%2# or `'%%`8B$1,1)`#K%`7e)rat`#N#`7m6`#U%Truncat`8u%`#5*.AtEnd l.`;M+`#Z%=isi `'X(`&/#`'T$`'>#`0P&`DX#`'h%emas`;G/55,215,110`+S&judul=`(4#`(W#,"PLAYERS",0,0,1,32,`#l-50,40,25)`CK$`%i-Center)`$'$`*A7`#B/`+;575,150,105`#x&`)(1`#>&`=D/0,0,32`#B&`(e(7`%y%abu`,X00`$@$50)
`&;*NAME",0,36,0.5,18,abu)`+r$`#F%STATE"`#B#`#I#2`#I3LEVEL",0.7`#I$16`#s5REAK",0.84`#L.`%8%daftar`QA.crolling`0s&`#I$`-'8`#C&`A?.`#<&`0a1`1Y%0,56`$.'`'L11,-100`#E'Canvas`#K-`#f(`%1#BarThickness=3`#?&`+v(`$e&`,#$`&O#`ER&iri`+C+`+<$`'^%emas`0P&kanan`#N..5`#P,`+W3`A?#)`$9#`*X20,4,1,-40)`$2$`#G3.5`#I)iri`*j)2`#Z%`#5)`36.info(nam`2v'`?iAif g`=U$`;1$o`;1){g,`?z0S`BJ$`#=1Map")}`;e)`BB'`?#,`$s$if v~`Cp(`0z%`BH-`#''`#B%"-"`Bb2isiPanel()`%?%c`%?)`);$:Ge`$y$ren()`$v#c`T6,`>r9`>N#i`>N:y=(i-1)*24`.$$`$C$,(`>d<),0,y`*)#22,`>V'emas or nil`.u%`#t%`>T'`#V#y`/o#22`#G,`>d;`0*#y`/U$2`49/170,170,255)`$G.`?2%`0C$`#h(`,c$end
`.C6`/9+`BH#*24`+X)="Map`Bh#`+9#"MapN`*m#`AM#Round`#A)`#3#"`,k&`#f$Gamemode`#J)`#6&`#l%`Cp&.." p`H9%`EAEif`>',`UV*`*F&`)f$`Ax4`b4%Stat=cq(`5/#S",7`8P#`.x*3`04#12,0))
co(`#V#`Wa)`?Y-not`$j-`%#H`$j#e`U:$Tombol `UA'`Y')v) b.t`#C#`$^%v`$a8`A?$`Zo&`$&'melayang: buka`3w% pemain")
`Vn&Hidup Kembali`E/'hidupAuto,balik,sibuk`$8$,`T'#`#.#`'2&unggu`BM/ampil(o`fU'`0e%IsA("GuiObject"`.E#`do&`&h,`0K%`%Y' o=o`66%`0n*o`1H$`km#`#l#`$1$ScreenGui"`-U#o.Enable`kC+lastCari=0`%7.hudDow`dW%not (`%b$`$5#`#.$`$Y%)`%Q$`i4(`$#&>2`T'%`$3&`il)`IA%g=h`4I-OfClass`Ql&`%8$if p`5S7pg:GetDescendants`36%if`&.&`FJ*`T^$Text:upper():find("WAITING FOR REVIVE",1`(i#`QU%`%q$=o b`M'#`5K*`'^)`#I$`'d(`&O+`#:)`)B$`#A$`Uk3d`'M$`Uht`7&)`9A%h`Ur(,f`#f#`Ul/h`Ul$`98$`#h$k`:/*`U.&,"d`#,&Is`#7'Down`#5'","Knock`#H$ncapacitated"`:B,`V<-k`[.&`HZ#`::+r`Z,%`Zn&c`%8.`#b$`-T+Bool`Zi#`);'`Zw$`$'3`(c-`,D(`(41`/f#`n>%ibu`pD%`#_%`q/#`/w#true`5/5`WA5r=`(#)`([/HumanoidRootPart`[Q(f=r`%[#r.C`EU#`na0ReplicatedStorage").Events`sz#er.Change`#0$Mode:FireServer(`,K#
if `2T#`$9#c`^c%`ulF`7s#`7F(0.2`_h(`%q)`YI&=c`$4$`&)Bif n`#Q$`-P(not`-2&`.X$`$H)3) n`&M%=cf`.m4`XE*2)`(K%`6^,`7h&`64$Lagi O`j,$s`7k)on)`6@(=o`)E#,"Langsung re`)A# saa`%*$`6x'_,setBalik=`$7%`7B% ke Tempat `->$`$:+`'t#`$6'Pindah ke posisi tadi setelah`$K&") `$9&`(g#`8%$)`=BD`%U'`'F#`'B*`,L&`=A,`'N#`;T'd9`&k/Sekarang",`#g#,"Pakai`&E$karakter sedang`&U&`:m&Fly dan Noclip`&q'cepat,terbang,hbf=60`%_$,ni`LK&`.Y'fly`&p#`#S%=on`%c#b`+n%hbf:`th#nnect() hbf`zl'`:i&n`/9/hbf=RS.Heartbeat:C`#g%`')'dt`,7:r`,7J`#V$m`#V5`9V'`#_&`,l%ot (`/q$m`<&#`j4C`Ic)ook`7D(.CurrentCamera`-?%.Look`ca$`#X%datar`ct%`[t$look.X,0,`#,#Z`%F&arah=m.MoveDire`(%$`i$&ik=0 if`#H#.Magnitude>0.05`*i$atar`#<.`%?#`#b#`$8#Y*arah:Dot(`#R$Unit`+%$r.AssemblyLinearVelocity=arah*`*.#+`%<*0,naik`#<%`&6(Gravity*dt,0`hX%`/p)Fly",fly,"Arahkan k`&b#`$t#/turun lalu jalan")
z`/<&`$6#an `#h#`xm#0,60`ED+`#F#=v`/;$Seberapa`#9$`+f&`,T'asliTabrak,st={}`,J2n`-2#`,M#if st`&t$st`,@,st`,?6for o,v`<z(`$C(`;K#`8I/o.CanCollide`%A$`'m$`#[(={}`9W+t=RS.Stepped`->0`-<4`sl3end`Bo1`,C#`Bn:Base`-c%`<R$`%:(`$-$`%4([o]`=v$`%b+`GD(`6j'`)T)`1c%,`'Y$,"Tembus dinding (hati-hati jatuh)`2N)Inv`Ha%Wall`(u'`#a%,cd,tinggiMin`)$%,5`Gp&kunci={"stair","step","ramp","tri`#+#platform","floor","`b7$","pad","ro`#*#path","bridge"}`*7.buka(o`0s(`'*A`G-%`cJ)>=0.8`#;%`^L&.Y>`%_'`Jo$`Gz&rr`Mq#`1d5n=o`DT#:lower`YF'`DV*`&F#`M$'`HU$k`HB,`$%)`$)(md=o`4'(Ancestor`4*'Mod`If#if md`4#$d`4VA`$>.`(b%`*B=`rE0mbok`.n&cd`$%$cd`.n,cd`.n'`.^#`.Z(`$D%`.WA`Ek&`.Z$`#[%={}`9/9cd`6J)`-f(Add`.x2o`@[%delay`eK#`$Y)`%V)`$x$buka,o`=1(`#($`&B$ini=c`=[%`>Q/`ab$`/X*`Lh(`/c6cd~=ini`%Z/`$Y,if i%500==0`C_.`de+`C&,apus `.x, Langit",`(X$,"Hanya`/l't`,l%an yang `,V$, bisa di-OFF`6Y(Batas T`#F#`$&'20,300,5`6b,`0.(v`'?*`*3%`,L$`%<%,"D`$[%di `$0#ke`#e$an ini`$j$dibuka")
;`'P(hal)`1o&Rekam Video`1l'simpan,penjaga`Xr&Hide,tRec,merekam,mulaiSibuk`,9.pulih`Vs(`#w$`5d5x`),)`#L$`,04x[1][x[2]]=x[3]`,.(`#X$`-/#`$U$SG=`Lk/Start`W/&`$*/SG:SetCoreGui`Y_%(`oO#`#7%Type.All`1&%`$J#`#l9("Topbar`#q%"`#Z*`/l1sembunyi`Pj&`&R3`%c%{`51/ubah(o,p,v`$e1`#Y$[#`#+$+1]={o,p,o[p]} o[p]`;[)`lP#`:I,Z`XD%`mS1`:M(`_K*`5v$Name~="RobloxGui"`#;,XianoTetes`#<2`*f#`#<&`&i%`&2$`%f%"`'&'`Ki$`,8&`&=%`_7l`%oI`$z*
if`%M%=="Touch`&(#`$9)d`$9)`s5#`1t3d`eh0`&,(d,"Back`;i$`:S*",`k@%`#h(Image`b:&or`#:+Butto`:U'`$)&`#>#`$$3`#'#lse`'_>`'h-`-izll`$G)`-jL`#[)
`%#(CS`%#0Captu`Y&$ice`2R'`;/(`lY#M`lX%(teks,pos,warn`xZ$`nt#`3%$`8q%`#0$=Instance`JM#`*)+`#E%`)q$`,B+`#=&ResetOnSpawn`<z%`#>&Ign`&J$Inset`;i$`#?&`wV%Order=50`#;'`.k$=`.t&`(8)t`$x-Text`)a(`tK$teks t.Font=`'y#Font.GothamBold`#K%`v4#12`#1%`wF$=`wM%new(1,1,1) t.`+Y(`#H%`&t#`#<+`*t*=0.45 t.AnchorPoint`Pp%`t%&5,0.5) t`Co'=pos t.`wt452,28) t`rO-t`&J&`(G&`&=,UICorner",t).`#.$Radius`$/#`P3%6)`fD'`584gar`55$`9K#`;/%Hide`'9$`5K%and "ON UI" or "OFF`#/#`/#%tRe`L2%tRec`#_$`:;%`#a$STOP`#_$REC`#Z$`y.#H`BD#`+M,`$+&`wz+5,-32,0,20),`(<%fromRGB(4`xO#40))
tRec`#u/REC`#r.`#q620`#r(co(`<b$`Bs,`8_*`<R&`0y#`9/)`8q#`')%`zb)`K*(erhent`9Z%`&M&`Cu)`$A)CS:Stop`>f#`/B%`$$%`$5#`#c%`-f&`$b%`$K)`$J.`#R#`$G1`$e)`;5)if `?R(`;S/`#>(`lH:`nh%k,hasil=`%[/`#w%`%e#art`%f*Async`#O(status,video)`%w=if `#K#`'&8PromptSave`$<%sToGallery({`#b#}`(y*`HQ(`(l#L(`CT$","`%+# gag`RE#buat: "..tostring`%0%),5`E*({}`)?%`&j)`%A#`:P#`ml$`&S$`1_$`&9*`7J$dResult.Success`%c$`&7&`3V#`*d*`%+-Tidak`Gt$`#V%`%+,`$I#):sub(-50),6`+O0`*,#co(`F+#`#i#)`Im&T`-R# Hilangkan`.I#`HU*`7#%v`,o-nd`0L%`2/&v`$@*`$&'m`.V% ON/OFF semua`8A%"`$S.`HO$Layar`$R5`RK#`,05`$d#Rec`$c)`$X#`$$$lewat `BR$,`/@&ke galeri")
b.`$%#Off=`u[/`$4&`AJ$`:.1:Destroy(`9v'`Ra'`N-#nd)`K:# b.main`$3-`q&(`,E%`,'$ly`<c&`#4$`[A%`#7+`Nf%`#7&anel`$Z)`$J'Q("M`X-#) `Lz5`'R%Jum`n>(nyala,besar,gx,gy_,asli,toke`<.%,100,0,0,{},`^%&`1<'cari`y:){}`#.%`Efl`c/:Gui`<e'`H)(`Zi&`ZE$"jump"`ZJ-[#r+1]=o`C6+`1z%r`4&2pasang(o`%h&v=asli[o]`,g-v={`_0(,o`<8#}`dd#[o`KM%`&G&,z_=v[1],v[2]`#8%k=`'[#/100 `#c$`<x%new(z_.X.Scale*k,`#0#`=2$`#1$Y`#>*Y`#>')`an)`#r)p`#q&,p`#n'+gx,p`#n&`#-#`#;&y_`7<3`/R&`jF3`[d6`$['v[1]`%a&`&'#`jM+={}`>N4t`_Q#`+4#=`EY#ken=`#)#+1`Zf&d`#4$`^T.`%)&`8a)`8N:list,`h%#0`yu%`$D#`*:#`$E$=i`cV$`z5'n%6`Zd'list=`,G%end n=n+1`+e1list`+S'`EZ&`8Q)`*K$`_P)`zx6`[h*Atur `.q*,set,"Pindah`zL#`*9#ka`IG& lompat`[G(Ukuran`#j* (%)",50,250`/=#`4?*`#u#`3g&100 = normal`#x(Geser`#p$Kiri/Kanan",-700,150,`#w,gx`#t&Minus = ke ki`4H#`#w0Atas/Bawah",-3`$q%`#w-y_`#x1atas`5E#jump`44-set(`M[(`3;/do`qm&v=Q("Farm`_P,`39&run = `2h/folderTiket`#N'g = `eK(`2m,("Gam`Nb(map`#P;Map")`Xg% indu`lw#`*D${`#Z8Effects"),`$0#`9h#ap`#J:g`#H#g`#F8}) do`%z& =`$[$`#R/Tickets")
if f`Cd+f`'O&`R5)`6X+`&l,f =`',-`/0%`$$,`^/( `19#`-d%f`6J3
if v`rO3v`6I# == `oH'Root`#E#`YJ$`$>%v
else`#n(`pM&`#k-Visual`#a%`5U%art = v.PrimaryPart or v`&l-Which`$u-
if`#f$`%w*`#4#`'#*`/e$cv,"Auto Farm `&d#`@)+
b.t`'x#On = v
run += 1`$x%id = ru`^<#`8>)`'>)`3B3`#d%badan, awal, pergi
`3I$`$C)and`,w$= id do`#w$`23%1)
`6D.`$)%char = h.Character`#<%hrp =`#B$and`#,#`*k/`(O/`)w'hrp or`#Y$GetAttribute("Downe`uQ&
`%F# = `H-$`ZC/ReplicatedStorage").Events.`>X$.Change`#0$Mode:Fi`Zv$er`nV$`&,)3)`*@%`(N#if`%W$~=`'/$`qX.1)`'G1`&7%, hrp.CFrame,`%6$`(?#`%z%`'i)or`'h#~`'h#or b.hindar`)%/`Z4%arget =`.7+b.ada`#0# =`#E&~= nil
if`#4&`fG&`_5$rg`tS%awal =`%()`%A'`wz&
hrp.AssemblyLinearVelocity = `Yf$3.zero`#M#`#l%= `#,$`>b#`$Q$`=A')`.J&`$V(`(f-`$AHif b.afk`+_%`#/#`.c#`#1+`;G+`$w6`#Q)`$z% +`$;'`Zh$ 3.5, 0)`Nh%`#p+`&q#`/<)`eW$`#,&,"Ambil stars/t`('#lalu kembali ke tempat`#o#"`#X#)(`uo7Anti Nextbot`Hq-jarak,pad`Hc%35,nil`5%.dekat(pos,r`@8&g=`8m>`#L%f=`786`-:$s`I%$`5d0`,0'`#o%P`hr0`#h(`65$m`64.`oF0m`5>0not P`$o.m`5S#`IN%`<6%t=m`14A or m`5o.`#^.`5o2 if `*_%(`*))-pos).Magnitude<`.n,`-K&`K:.`/r(`_k0s`F##`/h&`Pa%`7?#`tE%pad`Qi*ad`Qe+`#w-`XW#A`Sq$`Fo4`FZ.`FL$`6(,`II0`6(%=`6#)`P4'c`5t$`'_B`*,%r`5o#`5l6or`#H#`+f$r`N6(`,E#`OU&`33(`&b'`'M#`$f$asal=r`2A'ad`me-`$_%pad`Kj$`/T*12,1,12`#A$`lE$ed`o9%ad`p1%Anti`.A%Pad"`#=#`$<$=`0n)asal`%9'+`0g,300,0)`$4$`lJ%`.A'
r`2p5`$z'zero `%Z&=`$L(`$3-4,0`)-%`8R%`&D%t0=os.clock`)81`'I$`%6+`'L$+20`TS%`#c'-t0<20`)k.`cJ$
if`<V*=`)O%r`4S+`%gMas`4+$`,d(`Px'`#5/`MJ&Kabur dar`3L(`@g(on`*j#on==`&&$`iG.`QT'`#I#`dv%`-8)`f4&"`$*%`&f$: p`NT$`KK%,`5a+`LV(Jarak Bahaya",1`LK$35`LL+`'K#`LN&`#T$n`$:%`ck#memicu`$?%`Lb#anti`Lb-`%@$`01$`&N*`7.$cv) `D:%FK`D9#`&G)qO)`9j$Run=`9C$Ru`>.#0)`Tb*`#='`0L4`#B#Farm(qO`D/+`0(*`D.%qO`0r&`;:'Ru`T[$`*;+`1)1`D.&`1)_`?J&`1)?(`F0-`@W(`#B#`AE=p`&Z$Part`C<#~=`C7$`2-%(`Nm$p`,Y%`$?$`2<(-p`?v(`6m(>2`Wq$`DP)2`%I#`&o&~=`C7$`&F)~=c`$B&`-t-`%+(`#h&`8u#`j8$`#2&`6y)`#7'`7'&
`(v(`cu$`(r$c
`XO*`#,',"Berdiri di kotak kecil di bawah`R+#(aman`.O$bot)")`LO)Revive (`<j$ Down)",b.auto`#?$,"Otomatis ke pemain`,t$down`.&$tekan r`#S#")z(
cv`-N&`$4)`./#5`XW%`,W(P)b.`#a$Range=qP`.9*maksimum`$H&`$C#(stud)")`fO%e,qQ=`%N$K`BA(posisi`BA$`$=)R`$='Back=qR`$<$Setelah`%>%, balik`C3)semula")qQ`'k#`lU%`&q%nti AFK (20 menit`&k$ntiAfk`sR&kena kick karena diam `#U&")en`.,#`C)%U=Q("Performa")e(gU,"FPS Booster",oh,"Gabungan anti lag + texture polos + grafik 1`#k&`%'#Lag",fq,"Matikan b`s7#an, efek, rumput`#W&G`#j$8 jadi `#1%1",iH,"Kualitas`$7&dikunc`'R#level 1"`oZ7`%Z& Tambahan`Fm'RS,batas`Dm0Run`#/%"),6`oY1pFps(`7)$setfpscap`el*`#8',n`xU(FPS","Executor t`(-#support `$X# `#F#4`-S'`$G%stabil`zN%`7(%B`#S(30,120,6`eF-`%T#v`$t#`#f#`$q$`%5%v`8S)Dipakai saat FPS S`#S$me`7$#`&T'_,s`#=$=`:I%`#O(`:A2`$>$`%5%`@2#`$J%`$k#`&;$`$n-`%e*`#Q&240`%%)K`(u#FPS di angka`&a%aga`&z&naik turu`(h(jenis={ParticleEmitte`C&$,Tra`$r%,Beam`#-$Smoke`#.$Fir`#-%Sparkles`#1#}`e<'ti,co`m5#`MP1m`,#$(o`&:#`$V#[o.`us#Name]`tu%Enable`m[$not`#Z#[o]`=c%`#0$`&l$`#O'`&K%`HT5efek`'[&c`'^&con:Disconnect() con`ID'`p;-`r9#`g=(mat`r77`$b&`KK&`(*$mat`r*#`71)con`E/(.`dq(Added:C`$h%`)s(`<$&`&l%`oj%`K&6`<?&c`jk#r i`px+`Qs(`yi6con~=c`BI/`$Q/if i%500`rN'`:X(`q_(`D#'`,e'Efek`,c&Kurangi Efek Gerak",`2=#`2U'partikel, jejak, asap,`qv#api`+T'awa`*C/rata`(x#`Mk5r=settings().Rendering`.1*awal=`Wj#or {q=r.Q`3U#yLevel,s=K.GlobalShadows} `#E,=Enum`#5+.`#)#21 `#_-`+@&`/3$`$A#`Hd%`#v+awal.q`#c/`#:#s`%($`Qf)`0S+`/q%6`/p(`He&`68%Rata `tF# Ringan",rata`#C'`;J'tanpa`7E)`0K$60`3Y#`'c&label,hb`'g.info`-d&hb`^z%b`-b,hb`-a*`#p#`WC%abel`@V)`#3#`.56`CW*`#K#`QI,TextLab`Xo#`#C#`QP$UDim2.fromOffset(150,22`#G&`QV$Point`M;%2`O[$.5,0`#H&`D*&`#s%`#C',0,4`#G&BackgroundColor3=`#*$`PS%0`#s(`#L(Transparency=0.4`#D%Text`#j01,1,1`#j&Font`*^$Font.GothamBold`#i)`%z#13`%<&`S.$Z`b@&,t=0,`R$)hb=RS`,[%Stepp`152) n=n`Kh'd`Rg)-t if d>=1`^v*ok,p=`.)/`(B%`<v/Stats").Network.`lm$`#9#Item["Data Ping"]:GetValue`Qg&`%t(=`:?#"..math.floor(n/d+0.5).." |`#i# "..(ok`xp%`#L'p`J*#"?"`#N#ms"`&N0`2-+`-C%Tampilkan`:B$an`$x$,info,"Pantau`#>'ping`:i#tas layar")
`&V%ubah,cb,re`9M&`D^$`-G.set(o,p,v`251if o[p]~=`td%ubah[o]=`#+%`2##} if`#<&[p]=`-E#`#Q*[p]=o[p]`%k#o[p]`SK$`5(.`3r(`04#`;9%o`yd/`>2$`%.#"Cast`1i$"`G:%`2O&`#[%Decal`#X&`<f%d=o`Q*(AncestorOf`<F#`gk(`/Y%(m`<G$md`Qa-`#T'`Qh&")`$m,`-g*",1`(k%`$o+PostEffect`i/)o`RA-Noc`%r-`;z%`%o(`=c4r`-S#`=e'`3$%c`3$-c`3$(ren=o`sK'`=i+,ps`=l(ubah`;<#for p,v`#=(ps`>,5`(s'`;)(ubah`>(-set(K,"`7@+`%b'`b>%r`nw7`'d'Terrain`(?$t`UP%set(tr,"WaterWaveSize",0)`#=1peed`#>0Reflec`5P#`#@#`Ia$hiddenproperty`Ii-`#@,,tr,"Decoration`(:/`&[/set(`<a2,"`;%*",`;y50`*E$)
`pr$`@o*K`@g4`$P$`-R$`Az%
cb`BkS`#k+`(8&ini=cb`Xr$`Bw/`BkSb~=in`yo$`Bl0`$R(`BkU`'A$`Bm&`#1$`S.$",`-0$`Lk$naik:`>)/`RK$dan stiker map")`4j&`MK#mooth (Buka `O6#)`MX-`?u%o`a5$240 or `@+%,"Sampai`#:#FPS kalau`51$ HP mendukung`?Q'`Tn#,cp`Kg5rataBah`3P9`0z(`#=#`-;(`#<&`$0#`Kt'`3EN`3@I`(p0`$H%={o.Material,o.`.2)} `#=(`=w$`#1&.`'X$Plastic `#Y+=0`346`Vb#`33'`Ui%cp`33-p`Mr;`2i+olo`2l6`%2(v[1]`$s-v[2`93#`+F$`#m#`N2.p`.AT`)6&`.D2p`N@5`.DSp`.D;`$U*`.GL`->%Masih Lag? Paksa Lancar`->-`YE$`-=%6`-<#`IF$`Xb%(on,`hI$`O1#`#2)`/B$`#4(`)@(`dg%mua penghem`dT#kaligus, `a2$`JR-`#I#,gelap`M/$`@=%`%G&ode H`#p#Baterai`Z=9`%4%`#m$`%7*`X:#`%9,`#6)`%;$`#/$`0W%30`?6'`%@$`$/$`#s#`$-+`#t%`#7*`#u$`7s%`NL-`#s#=o`(o#,"Nyalakan`_M$b`%Y$ lemah: 3`&L#,`du&`4b$`&['`-n'`2+#`&..`&v$`Wc#`-1/RS:Set3d`98'`?;%`%+&`)x$`%x$`#n#`#y*`R($`#zH`&6$`>9*`*z(`Uf$L`4A#3D (AFK)",`%I#,"Paling`'L%`&C#AFK, dunia`J5#`am%digamb`G<#`vG%ur,bc2,burik`G=<impanS`GC9`RL&ma`FZ$`Qg#ma`GS'bur[o]=`#*$`GQ(`#3$`GP,`#7(lama`GOFjelek(o`$X&`62E`N#%rang=`6;J`Z$%ku`y1+`cw#:Is`1J(Of(`#D)`vO#aku`v$2`8i%Mesh`9+.rang`-'%`'W)`Tq#ureID",""`Ik.SpecialMesh`#qId`#q3hi`K>)`#Z*`#=#Template`#a2Pants`#a3`#=#`#a:`<5-o`yc&`#0*`#M$Accessory`$73Local`KQ*Modifier`KY$`%f,urfaceAppear`FV#`&b@`$X$",nil`KO7modeBuri`i<'bc2`+j%c2`;D,bc2`;E6`#2%`.*#`8=/`.@$`0F$`Kz0bur`Kycbur`;n,`$C%true
bc2`;zM`9y#defer`T:-`%Z)`$i$`.W#`<B%`$d'`<K*bc2`Gplbc2`<M:`$^'`<I#4`<IA`$m5while`%j%and`(x#`$F#`(#%_,p`%1)`[Y/Players"):Get`#0%`%>(p~=h`$$#p`0u)`EW*=`#<)`1qHn=m`2M$`#V6Animator`F>$a`CX)_,tr`%I)an`%1&ing`#Y$ionTrack`NT,`&V)tr:Stop(`;M$`'4+`#'#`'P(0.3`_*4`>Q#Nokia `-f# (HP Kentang`KA.`>^*`>HM`.q(`:W%`0:$`+V)`#E(`<#%`>aQ`yt'`lV%kotak`LU%`NT%`NJ$animasi`1B%lai`wY$`qI(ngkaPalsu,lbl,jalan=240`;=#0`1L.palsu`&F#`#L$`#)#+1`:w#b`la&b`l^+b`lZA`.M&d`#w$
lb`lj;b`lh70`lh%b`lf@b`ld;28`#F$`lcB`#J+`la0b`l^2fromRGB(120,255,14`#p%`lg9`#o%`le'b`lc)`0::`(%$=i`=i$lbl do`#t'`je'(`)/(+`jE#random(-2,2)`42%`-2%5`-24Fake`I;#,`)L#,"Angka t`jP#`FD#ja,`Ty#asli`Bv%berubah")
z`#l$`#X$`#r(60,999,240`-w(v)`+3)`7,$`#^&ya`k<#`$C$k`G;)warnaCC,sat,te`A$#`+a#`+c0`#M#`6h$sat==0`&^#`#W%`4s&if`#x&`#3$`#0%`+x)`#5%`f1)`+m'`i0&`#h&and`#R&`(M%`=Q%`#j&`,3,`)l#Corre`%*#`hn'`$R&S`hl/`/m%`$2,=K`$[#`#8&Satu`cn$=sat/100`#>'Brightness=`&+$`#A#end`(/&`#b$si Warna",-`-[#00,`(/,sat=v`'/'`(0#0 = normal, makin tinggi`#0%cerah`#U$nya`)K(Ke`#=#an Game",-50,5`$=.`(-%`$@7`J?(lur,cb2,kuatBlur,`IT#nil`2/#12`^S2gerakBlu`l7)`@_%cb`@_-cb`@_+blu`9j%blur`)X)blur`#L'`$Q&`2b8
cb2`xDAdt`pO(`$I#`<I#lur`*<,`$K#`*9,Blur`*.'`#U#`0O#0`%1$`*77`$*)`*4%`MU%ook`AX)CurrentCamera.CFrame.Look`4-$`N%&`==*putar=(look-lama).Magnitude/`12#max(dt,0.001`MB'au=`#@#clamp((`#k#-0.3)*`(m&/4,0`(z'`%g*`#-'+(mau-`#2')*`$=$in(1,dt*1`2<%`(/#look`<U1`)[#Blur",`)d',"Buram halus`RK$k`&4# di`$y#`+q*kuatan `#p+2,24,12`+v+`%B&`2B&M`-)0buram")
R`.<%tretch K`$J#`j#(`#;&`Ta#`>P0b.s`#D$Se`Y2%`#5*`^%&`$S$T`50&melebar seperti resolusi `#_%`54)tur `$Q&(%)",30,100,7`.g,`$X*Nila`FD%`#7,(v/10`ZA%`$b#10`0N0kecil`#/%`$w#")
b.perfOff=`rt*`5r(0,0`C3%`09#`VV&`(_(`@5%`#:$`A*'`#:,`8^$`#6+`Xq$`#6%`_D,`#D$`^o$,24`%O%`#9$`AT#`#p,`p+%`#7+`AK#`#I,ata`#5,info`$O)s`bs#`$P:`+m#nd)(gU`#4$do`-U%hal=Q("Langit`H/'`Q,$,aktif,awan`Zn&{}`#E&etAbu,setGbr`ae/epas`Ze's=`#n# `#)#`2d&s`FI%.sky`3<)`OJ#.skyA`#P'`Pp%`PS(`$n$`lg6`1^%p`Hl(`mO/aw`#e8`b2%`QF*`&1&`&+%{}`[z3aga(s`Oh$`yV1`Kp#ren`M?(o~=`%y#`4v#(`Uz&ky") or (s.`Gf#`[K'A("Atmosphere"))`5E%`6W&:G`4u/`WY+[o]`4s%`&F'`7N&`8&%`$[#`#?%~=K or`#6%SkyboxBk~=s.asli`#4'`*A*`-S*`(M0`#8%`#g%:Clone`#M&`6g2t`6d(`O^6`vg(`#V$c=`Zk$t`#T6Clouds`P6$c`#N#c`(j&`%B$awan[c]`i^$`#?'`XJ%`Z&5pasang(aset,`tR%`+z-ky`:;-`(_$`)L$f`)L){"Bk","Dn","Ft","Lf","Rt","Up"}`)^#sky["`'N$"..f]=aset`*w$ky.StarCount=0`#3#CelestialBodiesShown`%H%`-m&{asli=sky,`'q#ky`'n&`%G$=`#)#}`.6%s`-n*`*q("`#.#" or "`j_%`uX5`J&$`#s$=s`-R(jaga,s`IP*1`IN-b.l`0v#`4n-`3f%epas`ih*_ _,`0u$=`8Y&ky Abu-Abu P`%(#`7'.not `kR%`(<&`P9/ok,aset=`+q/writefile("nocturne_abu.png","\137\080\078\071\013\010\026`#+$0`#')13\073\072\068\082`#C,08`#318\00`#K-75\109\041\22`$2.5`$2$68\065\084\120\218\099\104\192\001\024\134\150\004`#f#130\243\096`#G$37\149\179`#f#`$q,0`$:%9`&$$68\174\066`#f#130"`':'getcustomasset`&t1`/x%`1v&`0U%L`-'$,"Executor`OJ%support `*i$ `$)$",5)`7=%`XP%`8v%`(l)`7U$`#B,`.j*`tU',`8f% abu-abu`Xv$`Xu%awan da`Xe#ahari")
gH`*d$Link G`$i$`%5#`-,#Url`,p#`*q,`#>&`Af&URL`%L&jpg/png atau ID Roblox")
`,'#Gbr`,'&P`%7#`$@+`,'K`.M4`,=2pB`%E'`If(o`f2$ase`IZ&`(.$`$b%"`&5%`%O%kosong / gagal dimuat`(2&`'k/`(2,`(Q/`(2*`zf+nd,"Pakai`$E&dari link sebagai `0G$`*F$
`>b.Shader`6U'props={"Ambi`og#"Outdoor`#4(`R6(","ClockTime`+3#posureCompens`Rw#","Fog`T0#`#.$End`#,$Start","GlobalShadows","GeographicLat`KV#","EnvironmentDiffuseScal`#=-Specular`#>&`#z$Sof`%&'olorShift_Top`#4,Bot`-(#"Technology"}`3_%C`a#)`#6%tema={
Sunset={L={`&E%=C(0.67451,`#+-),`&r,=C`ar%,`V4)3.8,`'#'=7.1,`'%2=-0.24,`')&`#p(`'0$=10`#$%,`'8&=20,`'9+`;L#,`'<0=72,`'=5=0.3`#?*`'?+=0.06,`'B,=0.1,`'D,=C(`&5#82353,0.168627)`#I*`'Y$`%M(`'c(`dF$`#3(.Future},
fx={{`2j${`;^3`%j#`@x&="rbx`3s#id://1009082031"`#F%Dn`#F4487`#F&Ft`#F4252`#F&Lf`#F413`#l'R`#l41946`#F&Up`$Z528",MoonAng`'U#`Vr#,Su`#4+9`#F#TextureId`#q(://sky/moon.jpg",Su`#J9su`#I&`?x'3000}},
{"Bloom`XR%,{Intensity=1,Threshold=1.824,`$d#56}},{"SunRays`#[10.18,Spread=0.12`#R#`cz4,{`,e)0,Contrast`*I#`cS)-0.2,Tin`kc$`*T#1,1)`%8$`Hn),{`,y'.780392,0.666667,0.419608),D`$y'42,`nV$=0,Glare=0,Haze=0}}}},
Shore`/E/42`/>%458824,0.529412`/H2.141176,0.184314,0.2`#e#`/_+1.921`/b)-6.399`/e8`/d+.7`$M#,`#,/`/y-`/v(`/uF0`/t91`0:,`/v.638`/w025`/x00.886275,0.294118,0`/x5.972549,0.64705`#,#23529`05;`$S$Map`08a88585370973398`0<828014535205529`0A785323615042244`0E777415797450913`0I82756693160237`20'`0N12320981098060`0SA4`0Sz5`0S'`/u:024`/v(463`/w#`1/B2.291`1/%0`0US2`0U*0`0RL1,0.8`*z&760784`0K*359`0L.2.97`0O$1.5`2^$`lE),{`'_$`0m$Ringan={`Fi#Sky`+4$pantul`#/$`10*`>($fromRGB(140,135,160`1.0`#N-50,`#'#78`1,+2.6`1*)15.5`1(40.05`<)15`0Q2`0<61`088`<u0`%8,255,225,200)},`/$$`)b60.7`7p+3`)b$3`)b$`7n;2`*s(8`7mT8`*9+.1`7n+`%M143,248)`$;#`*N2`#V-15,`#'#40),Decay`$#300,19`#E#`*x'`*v'.1`8I&.5`*w%`*Y$Malam`*X.L={`)C(0`7j,6,`8G+6`8:#,0.36`8k3`#>#,0.5)`*25`84,08,`&f#0.22`(p'`'aO`.w+-0.1`.z+0.`7,#85`/($`*#:6`*#*`)y$24`(07(`8K#0.38,0.65`(&'(`,p#0.1,0.2`#:#`'s'`'t(`=@,1.5`=B%enja`'r;17.6`.X.`;6125`(3+4`$z#`'p#`(236`>J#`%F#`(46`/C42`/C2`H_4`$L$`(cW6`-F-4`4b-0.9`4C$`(c>55`/d+`DT%2`/3$`/d;`7Y)7`)<:9`)7#8`'##`)<*9,0.`B*#`);,`CX(`3?$are=1.2`)@&8`)@$Ungu`)?.cuaca="salju"`)M-6.8`)M,8`)71`BT#`)7355`%&%9`.H7.1`(GJ.02`(J+4`(J,35`.2-`9a#8`.1>`J$+`5-%`Ix@0`Ix)`#Q$`(D582`,?&9`(D+`&B#2,0.9`(D+4`3U01`(A&6`(A$Huj`;50`(B%hujan`(B.4`3g,1`(@+`.O$`(%#`(@3`0q#4`%>#`.U6-0.2`(BI-`(C.0`88+-`(D186,`(I$96`8.8(0.48`Ky#,0.5`M'#`'<&3,`2f#`0r$`M>A2.`?N#`Z.&kelas={`'<'`)s)`Gs%`)O*`1?)`&-.`#>$`%6(`#u&`@z&`#3#`$D&`pA#,awal,`zI%tombol=nil,nil,`zS#`#P%licin=setmetatable({},{__mode="k"})`u,.kilap(o`eh)`z.$BasePart")`ew#`z&$`#=#`w:'`zm#`$A#[o] or o.Transparency>=0.5`fR$`p_/z=o.Size if z.X<8 or z.Z`#,&Y>6`#_5md=o`xN(Ancestor`xQ'Model`xP$md`%3#md`y(6Humanoid"`hN%`$:*`%O%=o.Reflec`x,# `#1+=math.max(`#:+`S&#`tM*air`'D.mulaiP`F;#(s) s.con=workspace.DescendantAdded:Connect`k6(o`vA%defer`kM*if`vw(`%M#`kP$`(b#,o`vm,`hw&t`$H(`&N6`(p' if t`$($air=t.Water`&G*`#60=1`mT9for i,o in ipairs(`$[(Get`&.(s()) do`%['~`%[&`(0)`%i-if i%400==0`#N$`yy(`&.'`z$(`'u-stop`'t(if`'w$`#n$`#.#:Disc`'k%`(=&nil`$##for o,v in `%N$`)x#`%9#`yR/`*$,`rL#`$o$`.IA`(<W`qK#ir`&;%`(-0air`([#`%J&`&E(`67#Aktif`&V2Cuaca`s-'w=`#Q(`#^)`$$#`0A%w`(?/for _,x`)7*.hapus`&f4x:Destroy`(N$`&b$`'O/w.awa`'P7Enabled`'L*`)71`.1#`%Z$jenis)`%n3{`%%#={},awan={}}`%v*w`sW&`:>#`#m#=`:0&`$>%p=Ins`'U#.new("`3X%p.Name="Xiano`$C#" p.Anchored`5^# p.CanCollide=`uV#`#6$Query`#4*Touch`#4'`43*=1 p`3p#=Vect`r#%(90,1,90) p.Paren`*A) `'p%[1]=p`%<%e_`%=1icleEmitt`vI#e_.Rate=`%w#`*b#700 or 120 e_.Lifetime=NumberRang`#r$`#T(1 or 7`#q#Speed`#N975 or 6`#O#EmissionDi`9m%`bu$NormalId.`c[$`$$#iz`$N&Seque`%H&`$&(0.1`70#`NT# e_.`Qi)`#V5`N%(`A$#5`8r#`Z9&`#j#`'a+`$M=3`%R#0.1`#_#Light`%Y&=0.4
if`*;$`-7$e_.Orient`?;$`%t#`'m&`#<).VelocityParallel`&1#quash`$a23) else`'W$readAngl`)h&2`#F#25,25`-*%_`)k&`)S&`1;J`%J(and`6a&`/Y$`5p*t:Ge`#i$ren`5e(`=B%Clouds`:y&`/B$`:o$`/0%`/:)`,J$`5V&`2+%l`+Z-`#w'cl.Cover=0.92 cl.`B>(85`#A$`C(&`EF#3`p0#2) cl:SetAttribute("Noc",true`$##`&V%t`->'#`#,%+1]=c`3y#`A/&ayar `(t,`#7#`%,-ScreenGui")`#C$`01*Tetes"`#;%IgnoreGuiInse`Bw$`#=%DisplayOrder=-1`#9%`%%%Z`#,%`%,3`$w$end
`;A4`%E$n=0 while`2m*=w do`'X&am`>e)CurrentCamera p.CFrame=`#*$`%r#cam`#9%.Position+`1g*0,`*,(4`-+#30,0)) n=n+1
if`'.%`D?#%3`<.'`$^$d`'2-`$7#"`%F&u`A^$random(5,12) d`05$UDim2`_y#`He$(u,u*1.4) d`$y'`#H)`e=#(`#t*),`#1+) d.Background`b+$`Jt$`N_#2,1`#E,`0C+0.6 d.Borde`nD#Pixel=0 d`(S&`&'$`%g,UICorner",d).`#.$Radius`%0#`#G#1,0`HV&tw=gam`@e#Service("Tween`#1%"):Create(d,`#;#Info`#k$.6,`13#EasingStyle.Quad`#9*`4W'.In),{`%d51,`'*'`'5(+`'Z/0,26)}) tw.Complet`El2) d`<_.tw:Pla`#2%`+e$`BR#0.0`22&`BR5bersih(`<5,`D%&`BY%`Bx(`#9#`Dy$_,f`2,)`#<#.isi`=z4f.obj`>k2end`Gv%`A*%`$q.lepas`$d$not`$h*`@H)`%>'`$j$p`$j)prop`@O5K[p]=awal[p]`@P-`@N(`P9$`#g4`$e%K`5u5o.`#+#Name`5'%o`+R&K`'f+ `QI%awal={},`&/5jaga(s`%a$p`BH*s.t.L`$t7K[p]~=v`$P$`%p#`BR#`)7(`7Q0K`7Q4`Tu#[`%P)]`R6)G`6&/`RT(`Rr&Sky`#9%(b.sky`F0$or s.t.`Z=&)`&Q%`&9$[o]`5/$`&c'`GU*`*Y0s`*U'`&e$skip=(f.`W/$=`$Q#`$P#`$O(`>A#`#F)`Xv)`#M-=="polos`Ia$skip`P**`+n.`%*-`=:$`)Y%`#D# or`#M+~=K`#v:`,i.`%Z$o`52,`%@%`)K1f.data`Hs5`)<'`*d$o`;L8`+?)`$g#=o`Oh*`+/.pakai(nama`0(.`.0z`.0z`.02={}`Bk$`.8%`%GL`%B%=K`%G+`A)(s={t=tema[nama],isi`Lm#`$3$`(V#`+u't.fx`$4#`,(#[#`#*#+1]={`+S$v[1],data=v[2]}`3M)s`TO$t.p`4f#`*S*`Ys),s`$o$`#O%`>Q#`#N/`5m#,`#C'`#U$`?M4`?C$`Yx'`&C'jaga,s`ZS%`7D%`7C4kaca,ck`2Z%`2V0diKaca`cP%`cKH`#<'kaca[o`1d$o`P/'`#2%`:b*<0.3`#:%Size.X>=8`#3*Z`#3-Y<=`cS%`$1%={o.Material,`X-+} `#=(`Jv$`#1&.Glass`X[-0.22`-^6efek`&5$n`&6#ck`$R$ck`Z=,ck`36'`,S%`Zm&`Uu/k`(a#`Us4`%/'v[1]`ZX.[2`+n)kaca={}`:Q)
ck`d.M`)d&`(q$`cb%`2K&ini=ck`bKlck~=ini`bJ5`$T*`bM#5`bMFe(hal,"Efek Kaca",`(/&,"Lantai map meng`cZ# seperti`&j#")
b.kacaOff=`%Z)`$f$`#o'`N@#`$=$b.shader`#T3`?P#`;L*`0A*{`v=#set","S`#j# `#3(uasana sore hari"`vo#hore`#Q)`#2&`#P%p`%W#`#M#Malam`#M(`#2# Biru Dingin",`#F$ bernuansa biru d`#A$`$;#enja`$;)ore Realistis`#f#tahari`$u$keemasa`#a$Ungu`#_(Ungu Salju"`'Q#git ungu pink dan salju turu`#f$`wk#`#g(`#2# Mendung","Awan gelap,`Pj$,`#l#tetesa`jy#`#l#Ring`#m*4K `#6'`%B' dengan`&c#ulan l`&l%}`>,)_,set=`*)$v[2],`,^(`/.$`.Y*n`>z$`Uc%`t7#`+q&n~`.E$`#O$(`)n#`)t)`,%$`:p#v[1]`X/%`FA&`#D%,v[3]) `$'$[v[1]]=set`1.'`QH(=Q("Gerakan") ;`.,(hal)
R`,M$Air Strafe V2"`Ly&RS`Ly0Ru`Lw(`#J%hb,tambah,maks,swipe`w$#30,150,1`69&ini,yaw=0`69)rp=RaycastParams`?Q#) rp.FilterType`4,$`#J%`#:(.Exclude`Ip/angkah(dt`13&c=h.Character`#7%r=c`5u#c`=@-`uG(Root`7c%`vV%`#V5`v,2`y*&`TS$m`DG#c`Fa-Downe`vY'kini=0`49*`YO%oo`4A*`Ve+`VJ&Look`VE$`%$%y`U?$atan2(look.X,`#*#Z`%F&putar=0 if ya`ma%`VD&(y-yaw+`#i#pi)%(2*`#/&-`#,%`#f%`$4$bs(d)/`x@'dt,0.001`+)$yaw=y
`(K'`5/)`EG&s={c}`$K&alam=m.Rig`(x#`(y$`'e'`#9$.R6`'&#3.`gT#m.HipHeight+r`;C%/2+`*H&v=r.AssemblyLinear`ec&`$B'tar`ku+v.X,0,v.Z`dF#`7E(`*T%(r`TX',`Zk,-`%9#,0),rp`(R*`$1#.Magnitude`(c0arah=m.Move`V<'`Fn#rah`#[(<0.1`yZ%rah`$$$`<5&`#M6`9*)`#X#`#K#Unit
`$k#`(0'`-s#`$y-)`%7$`#G$in(`._#kini+(`.r$`)I$clamp(`)7#-2,0,12)*8*`/0#)*dt`/P&baru`&..>1`(D#`#9$Unit:Lerp(ar`/y#`$E%1,dt*10)`,o#arah if`#t#`%l2`$4#`#H#`UY#aru=`#N#Unit*kini
`)46`)(+`#W#X,v.Y,`#.#Z`Y)3set`5'&hb`$N$hb`A2,hb`A2'`2*,`5^*hb=RS.Heartbeat`?s0dt`<$'`1^$,dt`Y2,`=w&`4J,,set,"Di udara speed terus n`43$ geser`eZ%cepat = bonus")
z`#z$`s:# per Detik",5`4X#30`8.(v) `)8$`P/$,"Seberapa`#z%`$H$ber`#I$`$*.Maksimum",40,40`5f$`$+*maks`$)&Batas`#x$`#n(Bonus G`%F#Layar",0,5,1`#l+`6t$`#m%0 = mati`@t#s`&W#`@B-set`9x$`B-%nd)(c`8s7Spot Boun`8G)tanda,nyala={},0`bo7`Ox0`#a#`GC$`U9,`$#$`Pe#`*e0cari(i`F5'`8%b`7H%r`/w.`:@rhasil={}`DR#`GyN`'0#~=id`1t/`Gi#6`Gi8
`OYP`OI/CanCollide`OZ45`94*z=`OC$`ql&y=o`:G&Up`0T$.Y`<H&iring=`b,&Wedg`$s&or (ny>`Pe&ny<0.95)`$s$z.X>=4`#.%Z`#.(`2W(90`%$%`7H&.Y>-500
if`$D%`%-*md=o`)R(Ancestor`>$'Model`=y)m`&=$md`>U@`8O%`(z#[#`#*#`WI#o,(`$m(-`9E()`%=(`WX$`bA&y>0.7`#s#
if`&%7X<=6`%v$z.Z`#/#`%b)atas=`$D(`uK-z`<+#0.1,0`A>'`&;C
`&;X`>e=o,c}`,g%sisi`)q':PointToWorldSpace(`%E*z.X/2+3`%K$,0)`9x(wah`BC(`=r'sisi`&1-1,0)`>'.80`>$%
`9v#wah`%k#atas.Y-`#4#`*>*=12`-8'`$B0atas`$/-8`?.+`)WY`#'0
table.sort(`#x#`5a(x,y)`/z&x[2]<y`WQ&`(R#`0J6`1C$=1`=F(`%$$,90`N/)o=`%@$i][1]`#7%lama=o.Archivable `#0*`mR$`#d%k,p=`Yh/`$R%o:Clone`jt&`#j+lama`1x#k`'Q#`lc%`6V$x`fS*`pN4not x`0g$Data`+e#Mesh`IO&x`7.-`V-(`$+>`%F/x.TextureId=""`Xl(`#L/p`#L'D`#L'p.Name="XianoSpot" p`49'`&p$p`4:)=`:m#`#6$Query`#4*Touch`#4)stShadow`#6'`c=5Neon p.Color=`#)#3.fromRGB(255,30,30`%8#`5^)=0.55 p`5P#=`#*$`-Q,.06,`#(') p`.w%`/(' p`lP&`-+'`;c$[#`#*#+1]=p`'n'L(`=<+,`#G$.." spot di`#3#i merah",4`_C+T`#?$`#g+`VM+`>($`#)#+1`c)&d`#4$`>+(`eX-`:A)`cN4`1/&dan`k:%`$6$=i`38$b6`+(%`>+*and`#3*~=`#f$`;B-3)`$&$`>i+`$z'`*J$cari,i`EV%`#a(`P%%`*z&`&B'tepi tinggi`ZK&warna`&z%`BX#pot`BV-`&a,`$P'`BeAPixel Surf`XWQlaju`XJ#4`C1&`I=#terakhir=0`CI'`XGtsurf`XDz`XDx`+()`Us?`Tu@if v.Y>5 or`TXK4`8I+`T?b`Zr/`St.`<N)`$X*-`#E#Z,0,`#,#X)`5$%d`k.*sisi,-`#)#`Rv#+sisi)`$&#`#4$`#?#`#4%arah`fn$`#p$y`#p*-2.6,-1.5,0`g:*kena`=K1`&e(`=Q-y,0),d*2.4`=B&kena`)'$`[q&kena.Normal.Y)<0.`=A$`#:#`(a&`G:*`B2)n`&G+`#o*X,0,`#3*Z`%q$`#[%jalur`'C#-n*arah:Dot(`TN$`#?#`(4+2`HB+liha`5))`bs?`$:$`(E+n`(B#n.X`$?(`$O#`$)#)<`Dn%`#^$-`#*#`6('if os.clock()-`/f&>`$v(`Z_,laju`+L+`_f(`$@#`%i$Unit)`3G%`0c&`$4(`[7-laju*2.5`[;$`#1#0.8*`0.(s=kini `YC7`$B(*s-n*2`)X-`')(Gravity*dt,0`?W'`B:.`Yq[`YbTsurf`Y^7`5L)`YY-dekat dinding: dorong analog lurus, makin`Xg$`Wd(Ke`#4#an`$%%10,100,4`XS)x) `63#x`8I$Lompat`pq$ dari`$E& untuk berhen`X,&urf`X*D`8A6Edge Trimp &`X3.`8JEedge,auto,kuat,`:T$`A2$`sV$,7`%r#`9$(vy,darat,jeda`9-#0`#M%`8tzn`=B$`>S'`8sz`8sz`nk>`#P%r,m`-.2`+.$(r,m,y) m:ChangeState(`o6+`#6#`&o#Jumping`%g&`9x9`hzCv.X,y`1<#`$q2p`)[#r(r,`nm#`b4&`8M+`#t*2.5,`Q:#`3t+`#930,0,2.5`#80-2.5)`8M$`'n%`8I;d`<5.(`%$#+4)`<=2`K'#`1n&`#7%`JI$`%z1`y4&`';&r,m`Ee$`G6(`cP%`,a#`K=%`)D)`tjS6`tj90.8`wy'`(Y6`_x'`<1?`tP:~=nil`8G-jeda`aT#`_R*en`%y$`<_'vy<-15`:^&`2c#=`#F#`#A#y>8
if`0s#`#3#(`#g& `zR#mpat`bQ$`*K/`:C$eda`8w*`,j)`9%'250,`$%(and -vy*0.9`'(#`:I&y,0))+kuat))
`a(%auto`/.$`#d&`$C>`3*$`73(`&0)vy=y`*&2atur`)i$(`&*#or`$F#`gY(`9<(`8n=`rP-`8l&`cJ%ot`$/2`:D=`5*$v`T0%,0`9e.`6p(`Pr-edge=`%W(`8b,bih`N1&saat`C6$`([% atau cel`rR*Keku`9x#`$>*20,200,7`rV,kuat`qg&D`'k#an`sv%an ke`af#")`u_'uto`S24auto`%;.Memantul otomatis setiap`)F'`%,(T`%Y$`$)&`Vf#`<-$`ue+`9^$`%)&ipakai `$f) `Rs#ombol`s4/mb=cq("BOUNCE",90,46,UDim2`WL%8,0,0.45`ef#co(tmb`$L(`1C5`1?%`+bH`&r'T`$w+`%c+b.`%<$`$P#v`TA&`#S$melayang: ketuk`>p%`.z$`&D%`>u#gerak`>v-`=V'`=J*`,,%atur`?5,
`?5)`&l&on, setToggle,`z,%=`5-$, nil, 14`iK&tn, sca`#L#troke = cq("AUTO CROUCH\n[OFF]",110,48`'a,2`'b$`'a#btn.Visible`$>&`U>&eys`/L.key(down)`c#/`m5&keys`o,$`#-#= require(`AJ0eplicatedStorage"):WaitFor`>x%`#N%s", 5`#?.Client`#=2Keybind`BQ&, 5))
end`$b#:Send`#E%({ `#-% = "Crouching", Key`#6.Down = down }`#v#`$#$`+8%un = `Bk&`I*+v)
on = v
b.c`#w#O`#2$run += 1`'R#Text = `(=-"..(v`2H#"ON" or "OFF").."]"`#[#Background`eT$ = `#T$`ef-40`)/#140`Az#dV
if`*A(`-=$`#2'(v`+=$`yw'not v`NS%ey`Gd&`VW/id = run
`cU3
`cI$on`cB$`&1(and`&h$= id do`q;#S:GetFocusedTextBox(`9B$`$,$`bi#0.2`8O$
key(true)`c/)0.5/`,r#)`#B#`%/%`#C3`-s%`#K)`(^(co(btn`1.*set(`fP$`7[$
R(c`4A%`)X$`2D'_
_`.T) = e`#M.`Mp$Jongkok`4N(berulang`#p(, showSet`#l&`15%`#s+`1m3`/W#v,`*j'`M)/`21%Bisa digeser")
`$=%`#K$`)6%
`$H5 Inv`/o$`$R,kV`$L#`1#$,`*m$1 or 0`gq'k ter`VE#, tetap b`$V$tekan`7H#c,"Ukuran `$H1(%)`7V7`2M#.Sca`'K#v/10`;h#,"100 = n`Yk#",5`$3%`Q_(`'$+1,20,14`$(,`3w%`@:'v,`jK$,"Jumlah j`(M%per detik",1)
ch(c,"Credit: novaro"`*=$(`)p*Jump")`3^%7 k7,gO=`)e(`#B#`$b(qV)gP(qV)`$O#`#E' bawaan game")`#d, Hanya Saat Jalan`#u*W)jq=qW`'u%ida`83'kalau diam")p`)1#`=T# S`&4#`<Z#`?6$",dz`#x)X)dz=qX`(r&`>3%`&m$`#Y#`$.%(0`'$$i)`%*%`(o*`%r.Y)`+b'cs,qY`-x)gP`+[%end`&:$Munculk`=H(`:t& (`*A%`+w#)`%Q%Cap`%N$",aL`$B)Z)aL=qZ`,X%atas k`)^'(t`VP%air strafe`#v&`'C#Power Custom",`+')q_)fU=q_`'A&`@6#`&7%`G-#jump`&A$`(N)`$*&`,C1`&O$1`$0)0)qE`,1$`ar$clamp(q0,0.3,3`&H$`#o%`&E%`6c#JUMP (1`,T'`$B&`xX&ansi`$H1`%U*1)kV`'s#F`J=$`$H%1`<^#9))end
,"0 = solid, 0.9 = hampir t`/I)")`,H#Infinite Slide")k7,gM`,D$`#>-`$T)2)kZ(q2`%e$`#A# tanpa b`(?#(`*^$s`#<#dijaga`%g&`#P$Fri`#p#",-8`$%)3)i.f`#>%=q3`F$%`am#negatif`b#%licin`*<%-8, -20, dst)`.f&q4,q5`%?$`&w%`%F86`+x)r,q6`+x)kZ`+x.`#t%di tengah layar,`3;&`4q%`)r1`$N,`3=$`36+q7)qC`*%17/10`*)9`$X- (`3e*)")q5`6I+`3r#Min`07%`&1%-10`KT$`'a+8)i.min`#M#=q8`'a$`#[$`(U* minimal (0`Lr$`(&&= t`1o#`)'&,0.5`$O$Accelera`@[#`$R%0,500`6O$`$Q(9)i.accel=q9`$N$Kenaik`1p'menuju `%K((`.P%300`'1#`+d$Air S`/n# `$J*`2@%Modifikasi `#L6,oW,"Per`0s&`0f$ d`j7&(hook Movement`0$&`%i#Nila`$'8
,`'I#0,260,oZ`#R&p`$9/`%R&26`%R5Lama`6q&`#9((Evade)`+o)ra)dA=ra`&w&`$6&teru`>Y#`Q7$`RO$`%Z&`+O%`R='`$0(",f`6t)rb)fz=rb`)R%eberapa`m-$`$*)(1 - 100)`0X%Lag Switch`7*,`#;)`$2)c`..(bw,rc`-o+`NX.=`'^# freeze`-o3`$3*`4g)rd)qH`-e0rd`-a8LAG SWITCH`4hF`$J*`+w)re)kV(bw,nil`4j*re`4j)`4iF`$K#Durasi F`&+$,b.lagDur`$A)f)`#8&=rf`Xk%ama`&f* (`?U#`rZ#s 15`%S&`Y;%Setelah`$3,Jump`$4)g`$4$Jump=rg`*T&`*&%`:&%s`#n%`$C&`=I)gQ`Sb)end `)g#Ez`r1'Kamer`,.&`#;'`,,'oC`%''`GO'di lereng +`VH%an`7.&`0&#`#m&",bX`%D)l)bX=r`wS#,"Karakter jalan sendiri`%5+`,k,`#x%dB`#x)m)dB=r`o-#,"Atur`$a'`$R(`$j%ensitivitas`%p&,1,o`w8+putar k`#A#`*d-
end`v-*`Zd'ab = Q("Mac`E'#`#:$slot, `NB$, busy = 1,`lQ#,`Uv6`W;(`W3%START EMOTE`W,:5`[k$`Vg/irim(nama)
	`Ta;nama`TW&`#/$`TP%`nV#`TP$`$-&namaEmote = ""`$B.rapiNama(t`R+'(t:lower():gsub("[^%w]", "")`rH3cari`$0#()
	getgenv().XianoAktifkanUn`_x$
	`#c$api = `#P-`#k#
	assert(api, "data e`%9#belum siap"`#n'q =`%=(`%g')
	`sz$ em`t$)api.list()) do
		if`#c(em.name) == q`wf,m.i`i%$	`#($rror("`$f$`;-&temukan: " ..`'D(`'Z+sedang`'^&`*%*`sA(epas(`BD#`N.$)
	`^CB.R`$_#s.Character`#-(Task:FireServer("`$P#")
	if`+q%`QI#`_r(	`*O<`^5E`di$})`'8$not`Du$`Qk%`$7%	`WB#delay(0.15`TX+`$Te`,9%`W[$	`(<%nd
	`'_2	`_@*`.J*`(A*`(''`22#kan(`&r$`/_#`)a+nd`#<#`$8*`%s%`gW%k, err =`qA&epas`&T)ok`#v$L`1,&, "Gagal`)M$`,>$`*C%tostring(err), 6`.'$		`$Z$`%p%`1V%true
`'I$`_Z/`$m6`#F+`$r&`)X*`)Z$`gSz`gSN	`(i%	`(N+Emoting..."`%@%`/h1 ~= ""`%Q(`-Rx,`2e*`%*$`*T#			`54$`.%(`#6'`(c'slot`%b+`.H(`%1'`dK*1`#l$`&0*`,S'`&2&`$E&`,o(`$/*`#t/`-#%`,q,ok
`$4+ok`iz$STOP`,u%`j*#`-.+	`*l&`-W%`,&?`+r<`ft'`fu&`.&')

R(tab, `[k$`%/$Das`fl(kotak = Instance`:;#"`i:%")
`#C#.Nam`9&#A1N`)^&"`#>%LayoutOrder = -2`#:%Size = `;:(1,`Rf#0, 30`$%&`m21`m,-3`#S#`#W+orderSizePixel`oA#`#=$Text`#n.`$H%1, 1`#g&Font = Enum`#/#.GothamBold`#o)`%9%1`%I&ClearTextOn`lb#`(8'`#B$Placeholde`#H# = "Nam`:K&`wq$`H/%(kosong = pakai`?f#)`&u&`#c%(isfile`)t#`#.$("nocturne_`#z#.txt")`n[$ead`#F8`ph#""
`>E*`$:(`&8'cusLost:Connect`2(+`#a5	if write`%$#`+5#`2g$`#8', `$d2,`;[)`z<'`&o&are`'q#tab`*u%daftar`*v/ScrollingFr`gQ#
`#K$`+&(2List"`#:&`*z-1`#;&`+#9180`$$'`+%(`M'&enc`Df#`#E'`*k1`$2&`%$#BarThickness = 4`#A&Au`I>$cCanvas`$b%`*r#`#>'Size.Y`#U&`#L+`%3()
`&F,UIList`%u$",`&o%`%K'`'91baris = {}`'_$:GetPropertyChangedSignal`/H$")`)S3`C-(`#k$Is`v>%(`+*%`6V&`)s(`*w&`CJ&b`CI)`$f#) do b.V`r/$`D3*b`#g$:find(q`.i#`w*$~= ni`LS#`*0$`$h$judul`1o3Label")
`#E#`)n("`#4%`)M36`)M#26`#Y&`)K9`#D$`0x?`#J$`0x:`#o(`0x(`#7(Wrapp`rh#`=y#`#<( = "DAFTAR`6Z$: memuat`87#`#J$`)7'`)G$
`>_5`KC(, ada`)U#, {}`#=&`>y;`#F$Registry`>mM.Items.`#d&)
	`)V#id`OD$`#;&.GetCount() + 2000`J/$`$K%berhasil, c`$u'`#a,nfig, i`:r#`%k& =`#^'`+A#type(c`Jr#"table"`#:#c.`1U#Info`#3%Appearanc`#88`*>#`B?&`#E#not ada[n]`=c(`#3%`CR&		`3n#[#nama + 1] = `#M#`=B$`;F(	`$q#.sort`A##`HN)x, y`P<'x`P;& < y`#/'`#i$`)q+`=i%(`)y+ (`=%#`$_$.. ")"`.S#`#I-g`=Q6`OL(n`/%)`SR#`(9$`(8%`=-4utton`@B#b`.'>		b`<OA20, `#'$`#U%`4_1		`0P$`.N;		b`.L6`#g'`.F(`#5& = " `Q:%`#8'XAlign`ix#`#s%`#9,.Left`#Q#`.G.		`2r#[#`4d$`)S%b`#O#Activated`4L3		`<r+`*1#`;;*`#4#`;4X`L=&	`Cz*`$*$dipilih`TA&, 3`Eb(`4T'e`Ce%`xO*`Cl)`+i)v) `iJ(tn, v`QY+`O?1`U'&`6##en`VH#`#,#`$>(`j,&`vO%`tq%)")
z`$j%Slot`$c$"`)7$2`#*#`$h*slot`c8$h.floor(v + 0.5`$;&Nomor`B#%`$<#di`Ak$`l^$2)"`*:#`,G$_, set`TT%= `&E&`#4%`n@#`$_&`$S*`K(%= v`$C%Jongkok`f:(`gT&`$V#")
`$4'`&F#`bp%`%u(`m$,`'f(`wl$`FY%0, 100`&3-cale`m8$ = v/100`$d%`wI*`P)#`))#()
`e1:Larp`Iv'Plrs`o(%`6A+Players`#K'RS`#I2Run`QR&`$5(rget, avaOn, headOn, legOn`cg#`&<%`#*,`#c&emplate, m`:6#Char`#>%hidden, extras, remov`:X#`9B$`9F#`9E%ld = workspace.CurrentC`hc$and`#?6:FindFirst`T7%`dP$vatar")
if`$)#`,0#old:Destroy`5<$`YQ.hide(o`#X#`%4$[o] =`?Z$`#h#`#9) o.`>K+end
`#6-= 1`OY#`gM.estore()
for o, v in `5S$`$/$`AV#`<N.`$?.`+c%`%B$`6I%o`6I)`'D$`#q5`&,,`#j+r`#j)`(+%`#k4r[1]`3z(r[2]`#r(`(wC`)U( `'3#`&Q2addKorblox(char`+-&leg = char`)%/Right Leg`::$`#G8Upper`#K#
`UD%leg`bC/`:O1{`$2), `#s-`#4&Low`#4,Foot"}`;2#`%=$part`%>5n`$d#`#D#`*H&e(part`NG'`#j&`&,#`;y,Part")
peg`?m#, peg`<%&`,D$`&y%", Vect`:p)2`3V#peg.CanCollid`#f%Massl`M%$`/+%`@C#`#N#olor`#I&terial`V718, 65, 68),`:y$`#O&.Plastic`'9&c`'9)`&@#Ge`&:$ren`n@%if c:IsA("`a;'Mesh`T(%c.BodyP`'-#`<8%`#4&.`'m$`(d(`*i#[#`#,%+`<'#{c,`'g#} c`+Z(`Kd)`'J%mesh`RX0pecial`$^$
mesh.MeshId,`#S#`<W#ureI`kF#rbxassetid://101851696",`#=3254"`#w$`$e'peg`T<&rop = l`(p%`FT#`*w(`&:#0 or -(2 -`#J#`Ql$) / 2`(?$`Tb#`#j%`#0%* `#,$`wG$,`$4#, 0`-U&w`%z/Weld")
w.Part0, `#,$1, w.C0`$*$`)M#,`$'6`#T#`%V(peg`#4(char
`/z$[#`#+$`(*$peg`bs$-- posisi aksesoris relatif terhadap bagian badan`0?.placement(handle`%f&att = `#7$`.'-OfClass("Attachment`/z$at`.8$`+R&`.I#`+U(`8c&`+Y4part`+^$Base`.M$`#t$`*L%at`=k#`#K#`/f-att`)*#`$T#`#L$`1Q*par`#C$,`#@$`(j(att`#0%:Inverse`8P%`#'*`%G%w`%D)`&<%`%B3w`%?$`)>$`:G$`)B$`#/)1`%S$if`#?'=`'<&`%3+`#Q%`%6%w.C1 *`**#`%(-`#R+0`#R(0`#R$1`#R(`%O'`#V%"Head"`*q.0.5, 0) *`$f%`*f%.`(o(Point`$%-`*+-wear`7A%`:,1`1h8o`&h$Shi`))#or`#5&Pants`#5+`#G#Graphic`#<+Body`3e#`#S,`2g.`'U#`2;5o`2;%
o`2;+
else`$w(Accessory`#t&`%g%d`%g)o:GetDescendants`%g(d`+p/or`#8&Decal`$$%`88$`<?%`#'*`'B%`jO#`0q/F`#:#")
`#C$`)<%`#0%`%M'`An+`%p$`0F3`#[$`(E2`.U<`(Iz`(I5`&7$c = o:Clone()
`7U)`%Y7c`(T9and o`?*/H`,B#`$F,part`'7$offse`4U#`36'o.`#V$`38&re`;f#`>;2`#n&`@S8`.5#`1r#`#m#`$R)`/s%= `$>&`&,'`1HTJoint`*+&`'P$`1e)Constrain`4/& w`HM-`DL#`/r$Anchored,`0+&`?L*`#6%`?O0`?V*`#[&`:=&real`4O(`'D$`:.Wreal`$V&`(<&`9z*`#=$`$R&`#:'`,A%`-m0head, newHead`FB6`(C$,`N2'`(g9head`cJ$`#y%`(s)face`$:#Face =`#O#`::6`0.%`$l'`#K=
if`$-#`$I&`$0#`$I)before`(*#ce`@v&
`#0* =`#[&`#B'`-U2{`)a% =`Xp*`#o-`$<%end}`'B+--`=g$ pengganti kalau tipe rig`S(% beda (R6 / R15`-a&body,`#)#Root, tracks, playin`BO&ANIMS = {
R6 = {i`-;$180435571, walk`#5%26354, run`#4,jump`bq#5750702`+_#l`#m&6148},
R15`$/)507766388`$/'507777826`$/&`#F#771`$/(`#5#50`X3#`$/$`#G$968},
`Ti&`:1'feet(hum, root`*A$um.RigTyp`E;#`H4#Humanoid`#;%.R15`=6+root`EF%/2 +`#j#HipHe`Ez#`<R)`#L.`#P/`<,2follow`PL+`%,'`-34`+I'`%2&")`7i$`-:0`%S&oot`N/%`)A(Hum =`#-#`$.@`Q;&(hum`x%$oot`#,#`#p%`2R%`QR)`*I&`1W)`#1)`Hu.`(%#`#r%`+0() -`(?.`H>#`?V9`<p3`9K&`<p+`#8%`<p*`#O#`X-,< `Cb$`Z9&`%U#`#y3`[+$.Local`#i*Modifi`=P#1`=t+`:Y%ache =`#+$Model(`'>#`#;$`P?#`#-#~`)1$`?o+`&%+ach`7y#`&&z`&&*`5D4`5;<`#L%ne`Ye#`5$'(`bM5`)P%.Posi`,P#-`#W#`#3').Magnitude < 1.5`&:2`+Z#`&9H`(>%`:E(`:4&`(S=`%M#and 1 or `hc#`&?)v`,#&AssemblyLinearVelocity`#I%spe`_?#`XZ*v.X`to#v.Z`%k)`#T&ta`q6#"idle"
if v.Y > 6`%@$`#B'jump" `A:%v.Y < -8`#G-fall`#G'`$X$> 1`#I.run`#H0`#G-walk"`,L&`#9$~`Ad#ying`&H#`6_$[`#?#]`*F'`#E1`#6%]`#73~=`#o1`#I.:Stop(0.1`pT$
`$3&=`$k$`1T&`#o+.IsP`#J%`#y*`#@$:Play`#w)`%d%`$X,`+Q#`&5%`&6'or`&H&`&p%`-B%`$-,AdjustSpeed(`rr#clamp(`'<$/`$$*`'[#`*C#6 or 9)`Op%2.5)`PH(`6A-swap()`3r# =`@#(`E(-`,jRScrip`,l(`Dc1`6NU`55&`#U4`7f3`$2%.DisplayDi`Dd$`:x$`:w,`#F1.None
`kh/`$#&EvaluateStateMachin`/M(`zJ#`0Yj`H7(`0h*`#1%Query`#/%Touch, o`HE8`HS0`'j'`:)'`$=& =`Hw$body`cq%`Q2,`#=$`G_'`4>5`D?3bod`1p&animator`#9%Hum`a$7`#M%`75$`J2,`#?'`;d$Hum)`-$%`Cp'`pC%nil`'m#n`OU#i`UZ#`'p$`D2#[`([&`ALBand "R15`.S#"R6"]`nP)anim`L0/`$y$ion")
anim.`#4'`i-1" .. id`*U/`/T&name] =`&j':Load`#w'(ani`&*'`#O$.Loop`(T#nam`3g#`5?$
`+,#`CF)`'r#`HW%a`(k# milik sendiri yang disimpan Evade di PlayerCach`6u&`<i#Seen,`I,%Desc`0e.`=y+`Y1-`*''`.r/`$;)`<,'entr`KB#`#e$and`#.%`#d.h`f=%`C.'try`#R#`#-#`$:5"`bH*PROP`Jf#`Y9%,`Y/%,"`Xx%T`#;&Face",`cx%"Torso","LeftArm",`ms$`#.$Left`uS#`uf%eg",
`#_#`Y_#`#e&`#0&`#j%`#2&`#o&`#B*Leg`#B+`#3(
"`Hl$Scale","Width`#0&Dep`#0(Head`#/&BodyType`#3&Proportion`#5$`KZ/describe(model`Ie) = `#6#`5'A`qX%esc =`#a#and h`/R8`4V'`$J#p`-B%`IC&`#n#`<##`*e'`I>0`$A$old`/b#`4L&`,a#`4O(`))#`.s#`-x/old`-u'desc`#0$
`#.( =`$N)`#A%`-Y'`$L%k, a`a<%ies = `6g/`%+%desc:Get`am&ies(true`9M#)`7F0`#S#S`#S-`$^'`#p3`5Y$`#w%`UrG`3?)v`3>(old) do`%H0`&C+v`$:#`KF'k`'v$`%EC`&Z)`%1*`7p&`WA$`+$-build`Qb%restore()
mappedChar`6/$`Ie%`5u$`E[%hown`fj&if avaOn`*1$`?2%`dT+um, oth`1[#`RcF`_&5`R,5`,H&`$4$`,R%`7Q'~=`#<$`#4'`F>$`%>%`AI$`Ff#`q')`Cl*headOn`%L+`M&$`#i#`av>`#Z#`Mx#hea`>S4`ar#`lZ:`O2&`OD(`_(%`o>+`O+1if leg`%6% addKorblox(`%4#`#S$`Qp9`7L'`#<&`R*?`)39`2@'`#Z#`0s'`*4#`#t'`&u5`ix%`'q#`#d#`E8-`Qf&`#i9`(D)`)F#`'nz`'nB`'j7`%W-`.21ownBody`;g'cam`Bh9`.-%ub`&B#`,L$cam.`#B$Subject`O:#ub`#@#sub`%?$`-3(`#;&`D)&`#2,`DY%= `<8$`6,+`#X)`?D)h.`t.'`L33tep`%W(h`Vm#`%q(`7S&`#<#`%G#`WY8`7g0if`#x$~= `1h(`s-#`+u)`+M#`+x'or `IM#`kr$`+,%`%O%`$/%`2t)`$4&`#U#`#@#`dy*`+1-`%o'update(`3Z*if con`)F%RS:UnbindFromRenderStep(`I$$Larp")`#R$= nil`$S&`&M#`-c$or`,#&or`*K$`&A0`#g%`J5#RS:BindTo`$<4,`GS$`#@$Priority.Last.Value,`8<*`:^(err`:T'step`(I'`7n%
warn("[larp]"`#S#)
`%yB
L("`$j%tostring(err), 6`SH'`#,$
R(tab, "Copy `Lc%)
gH`#:%Username", ""`%@)text)`oc&= `#3#:gsub("[%s@]`#S#)`(^#, "Ketik u`#r%, lalu nyalakan `$I,e`$b1`$G)v)
`(=#`8>( = v`9g$`)_'`&n%v`(N/task.spawn`@.*`'d(result`?@1`Xl#`%j%= ""`$($error("isi`%V' dulu"`5w*id = Plrs:GetUserI`(5#NameAsync`?P%`Cl-`#T&`CN1From`#n$(id`#Z&info`#Z)`0%'AppearanceInfo`$?$`#Y(rig =`#b#.p`Ik#`'@$`P,&`Og$and`P68or`#?56
`B)(`D2%`1r&`$v#Create`#Z&`0>#From`%d)`F-#, rig`+'#`(Q'`.?$`1I1`,d*`,(("Gagal copy`OT%: `Q8#`,A'`(s$), 8`MB&`,B#`*1)`#E$`*1(`$,)`&V$`#x%`)G$.. " terpasang (`#?#`#i$`@C@`?q&`5k$.. ")"`.4&`#(#, "Hanya terlihat di layar kamu")

d9`,n%Salin Info `'1#`,s*`+v'ut`Il+`sj#`:u({`8y', h`%86`PR$Gui")}`;<#`;i1root`^4>`9;-o`8Y&`BE)path =`#>':GetFullNam`.y%path:fin`Rp&, 1`G3&or`#[(`%C'Anc`6;#`%F'Viewport`ob#`_l'ut[#out`It$`$S#`q>4text = #out > 0`NE%ble.concat(out, "\n`>Q$"tidak ada`P@$`mR#setclipboar`?p$`5N&`#;),`$8#`jc%rint`3j$`*n*`(u#disali`2X%el di chat", 5`)w&Buka inventory`1?#`3z%tekan ini")`5S'Kosmetik`4*)Headless`4',`98&= v`:S'`5:%`+<=`$&&`A4%`$%-`AX$`$$1Kaki kanan `#_&`,3*Jalank`#@$`eW#LARP`,8,`5I>`:2*`#D+ad`/v%game:HttpGet("https://raw.githubusercontent.com/bangagoyy/LARP/main/`$q%`$p#))(`2&,`P:&`1a.`1R.`:s$8`?<'`(j&Skrip luar, isi`'W#`*S#bisa dicek")
b.larpOff`RV,`9P%`(S$,`'Y'`iC1`2T(`$N&()
do `eU%l=Q`_7(R(al,"Setelan`c'%")e`#9#Terapkan `#B-,`$g'rn)fI=`5/$,"N`<,&agar nilai di bawah dipakai g`.U#z`$/#`#v$ `rT#",100,12000,1500`$3)o)dG.`#H#=ro`$9$Kecepatan jalan (bawaan`$,# 1500)",10`$5,Jump `_Y$",0,30,3`$3(
rp)dG.Jump`#F$=rp`$9$Tinggi lompat`$7'3)",0.1`$01Cap",0,20,1`%=)q`$,&Cap=rq`$)$Batas`$(.1`$(%
;`,.0RS =`%_#:GetService("Run`#/%`a<'on, amou`nZ#`)A%0.7`#A%NAME`o9'Stretch"`[50`Cu6NAME`Zp%`Jd;`M@;`-$%cam`J%$`M:&`n5+`#6(.`vu$abl`La,`G_#am.C`5[#`N7$`#0&* `#,$`n;#0,0,0, 1`#*$0,`&B$`#/$0,1`,R$`Zt(.s`&;$Set(v`/(#v == o`>)0o`28#`#E$`8V#`I62NAME`I/4`%^$`I1$ + 1,`&l#)
els`J,#`'Q8`8''`%&'Nilai=`4.*`%b$=`a[# `.k$K`$?# `(t&)
`.l$`#:-,`&&*,"Tampil`-@#di melebar (gepeng)")
`,.$`$O#`#j(0.3,1,0.7`,/(`$e'`cG&,"1 = normal, makin kecil`#/%`$T%",0.05`*A/find`&b#(obj, key`4+(bj`(&+`Nm&`eN#`eK,bj`fZ#ttribute`>H)n:lower() == ke`Q&%`#x%`%9#`)_$`?J$c`?J)`$#%`X70c`?F$`%/#Base`?G%c`>_#`$=:c`)J%`Wt9gam`Sq%plr`&Q&g`s_;G`3f#`#o& = g`$_#g`rr5s"`sK'f`sy$`#L.plr`sv%`^K)udLabel, lastSca`SR%, 0`%<.hudLev`uz*`#=&read(o`$M'o.Text:upper():match("^%s*LEVEL%s*(%d+)%s*$`u%%`g-#`$W$`g(%`#0$`Z.*`$3#`#<&`Tz,`#>-`kV&s.clock() -`%W(< 3`*M3`&#)`#^(`E7&g =`FnC`+_&pg`+^7`G/-pg`G->Text`%R#`*b%`,k#:Is`#W(Of(Z`#?$`'X%`dA%`&y&= o`'m&`($&`+%*`3.)levelOf`*w*plac`rM#{plr, pl`_*0leaderstats"),`+i-`#V#`aY(`K,$i = 1, 4 do`$5%v =`/Z)`$C$[i], "`$e#`'*$v ~`[G$`',*`@a'v`ly+plr`cS#`#O+`+>(`_G6card`(u't = a`'Q*,{Text="",Font=`5b#Font.GothamBold,TextSize=12`#/#Color3=j,Background`#6%`#*$.fromRGB(2`<t#20)`#M)Transparency=0.25,BorderSizePixel=0,`$;#UDim2`9$#1,-8,0,0),Automatic`#E#`%&#`#6+.Y`$r#Wr`dv#=true`#4#XAlignme`%[&`#7,.Left},al)
a("UICorner",{`#,$Radius`$a#`:a%8)},t`#P%Padding",{`#-%Top`#O*6),`#<%Bottom`#?4Left`#=*10`#>'R`AO#`#?,`$M#`)S&`(r#`9E$Cek `)4#`39(loat, scal`=3#q("`10#: ?",120,40,`'9(0.15,0,0.45,0))
co(`#g%`@-)`H?$`$>#`$:# di Laya`F1*v) b.tombol`#h&`+H$,"Kotak `,*# melay`Vs#`Hs%geser`:g(Ukur`LO#ta`%R% (%)",50,200`FJ#`$A*`%b#.S`%h%v/100`:z%00`;$'",`:['min`@I$`,H)`wu#s`#9(d9`')%tak Data`Hw% ke Console`%t)`r4(bj`W<*h`W40`089h),`nm*`WJ$if`<='`S<%"[`&m#]"`$=#`VV,`$W$`<RC `#t%   ", n, "="`()&`<Da`Ua$`$.*`<R$`$3%`<=%`yV0`I8$uka F9, `LT$kalau`)a%`OR$muncul"`RX6while b6 do`HK/`(k%lv =`5O)h`X6$?"
`+0#`/O# = `,Y&`QW#lv`#b&in`5s$"Kamu:`*s%`#G%}`#H&s`9>1`(x-`wV#s`(T$`'?1l`h#%`@bT~=`6E&`_?%ines[#`#*#`[s$`#T$`ch#`T;.`'r&`'n+mine`&>&`^(+`#z#`^*%`&H's`cX#`O=&lain:"`ci'plr`%e)bR:Get`A)%`%d(pl`vM#`7z$
list[#lis`a/&lr.Display`%@' - Lv.`%D#(`;.,`(Y%`%J(`.n$`%H5s`aN&`W8$`*6#wait(`LI%`WN&)()`3T%ESP`U[&ESP`UN1r)b.espP=rr`0p$Sorot semua pemain + nama + jarak`#v*Nextbot`#w*s`#w$B=rs`#w*n`#M$`#k2`'Z%Down`#o*t`#o$D=rt`#o*h`aO#`$k%`4*#down (merah)")end `St1tab = Q("Visua`6g)`<p&muatUn`Bp+Http`T;%`TY2`#B)`#u'`U.5eplicatedStorage")

if getgenv().`$H$AllStop`*)$   `b)%`#J5)`#F#`#@(u`#@#_all_enabled =`ih#`@3&`#N<`A%)`#zA`uQ*nstan`&H#{}
`%&1I`#D(`#O&`'M.`:I#`;o%`$x>`$M#`L.#`$9:`$:(`%$#`'r&egistry`rC#quire(RS.Items.`#?&`(F&Skins`#L2`#<#`#I&Inv =`#F)Client.`(y%s.UserData.I`k#&`#_&`9%'`*4(`#n)`#g'Asset`9R(`#;%`#k*`%N4Objects.Game`#e(.Data`%f.Remot`5h#RS.Shared`%1(`#@%`#N%Equip`#6$, Swa`#/(etSkin`#2$ =`#z&.`#T#,`#2'SwapSlots`#6)`#_$`$/%Task`#k(S`$M&`%;)`#-'Task`>R&rigSetTerm`*+&akeE`#m%nil`)&&SAVE_FOLDER,`#0%IL`bH#`)l'",`#0)/state.json"`'B&OSMETIC_SLOT = {C`p+$c`,A%, Unusual`#3'`%+'`#5'`$k&`#C%arryAnima`,3#`#:&Nametag`#3%}`%<&cache, all`$G&`:y#}, {`:i&`-)'is`#G&(id`/X$`#k%`B*#che[id]`#;#if c`M/2c`,i#`#_(ok, cfg`oy'`)u&.GetConfig, `$:,r`fn&`$6&ok`v2$ype(cfg`Y'#"`7n#`;@% `#$%`#f$`:3#cfg`)t$`uF#`</#`#5*.SlotTyp`$2$   `$D#(st`%L&and`(4,[st]`/y&`9_#cfg.`&R&`$3#`#_%`#>%`(-#`#;)`$7#`&?&`&r' = r`#5#`SB&`P5)skinCach`2R%`(%/SkinId`(#1`#^'`('S`u#(`16#.I`$7#`'w(c =`'d&`RY#`5^#   `$E, = c`%R*c`Rg2s`'T%Of`%?-`)ZJ`[r&`)J9`)$/`)69 o`rz#`d9'id`VO$`$Q,unt() + 2000 do`'4&`,i,`':$`-J*[#`-X++ `A1#id`Gs'`(x&lotOverlay,`''#`#0%`.5.`#K#bs`#G%bs, loadoutOb`.d(`#S)block`9m#0`$9&`'^(ave(`&z$`HH/`,K&`_/%isfolder(`2G)`%j%make`#@2`*8&`.#)`8Z%{}`#<'for k`M%+`%x)`Lu#`#X#[`Fh'k)]`kW&`#k'writefile`$O%ILE,`?v*:JSONEncode({slots =`'@0`#8#kins})`&#$`D[&`Ki0`(y'`$C,`b,%`%q,d =`$Z/De`$Z#read`#h-`'H(`&>0d.`%5$or {`Q?#`%=*[k`&<0`#i3`%f#`#i)`'>([tonumber`'4/`Gm'`8z)`0x3hook(n`Pd#fn`%E$orig[name] =`#C#`&o'Inv`#<$`#P$`,3)`#v'effective(slot`/W+`(=,[slot`1z'o`C0+`/V&rig.Get`/(#ped`#y$`%_'`#Z&`6^#`hw3`0M*`1Y2`%&'Skin(base`%*/`'<)base`%*D`#u(`%&crefreshLocal`to0reAll`+[%`kf1`0N%`We$`,:#o.push`$i(`#X2`1%$`#X@cb`Sy*`1R'`#^)cb`&&+`%E*`XB%`#J#`#;*`X3(
`*o#"Owns"`bU)`6(&if`H=$and (`4S-or`9Q+`q5,`It'`'A*rig.Owns`$-#`,c#`$L$Is`Ah$ed`$R>`6,2`$@>`$,(`$F.OwnedId`%v+`*p*`V*%`%1&`#O#`1h(`q+#n(`$T,`#V#`;z,hav`=;%`(Q)id`(Q*ist`(K#hav`;c&`%H+`#X2`8n*`#c#`$d%`#j'`$h#`WF(`9:,`$)'`Vb$sor`V_$`;y+lis`j%#`&T&Get`&+#By`;P&`&a*`=F&`&i6`#d0`#V-`'#*or`#/#`BR-`#R%`%U%`'Bz`'BF`;:.`#r'and`@V- =`3o$`?1#`'l;`DN+`'X5IsSlotAvail`@[#`'U-`,a0`&o,Inv`2m#`'V*)`'$,`,w9`$I+`$>%`)J,`5x&`$i7`,d3`6a=`#I%`8&.`$H,L`2I$`.M6r`*^)`#N%`.L=`am#`)6'slot`?q,`9A(`)v#r`9G$`;R#`Dq$`%9.`Ia#`(B(`&O2`1y)`&M8`#a(`*/#`$w.`$t(`(j)`fs&`+2)`&v-`Y5#d`)//,`#z$`*q5`9D#,`G^&`30'bserveSlo`'a+`&j$cb`'i*en`Wh${push =`v8*cb(`+@'`%%.or`)Y5`&3#`/#$`BF%is`L4#`4G#`$i(`$[%`wR+try`9a#`wb&`LW#`:e$[#`#,%`.-&`#Q#`&.+`GY0`9R$disc`#7(`b7%`j8'fin`%3$`I?#`$$#`HE+i`'c$`#P$remo`&'%`#R#i`(z(`Bl'`'Q+`,:1`'N,`&B1`,C&`#L(`<O&[#`K5)`&,%cb`&)i`$*(`)I(`&)9`#R*`&,8`AZ%`&%*`Bb(`0c>`B?1`0^.`C^)`$D,Worn`$HX`#d&`$L-`Dia`$%5`DmP`.h.`%e1`.ha`$y)`.l)`#9(`.hC`#Q&`.hB`Er$[#`#,%`.hw`U,&`.hE`#R&`+^2`NF/andle`26#`1Z%`5y)`YH#`2f$~= "`Sq$"`?B4`;NA`)O$`)h)i`qJ+`%Q*`Nr/`_h+`#A0`#@$`Wk$`K^(`<u3`6^.`6x+`je( =`Gn.and`-Q$`Hs+`C>)`YW&`#H'`>'4`%^%`$3#or`#Z&`&&+`%Z2i`%8(`%d.`%Q.`c;'`';)`&yh`:J2`RM2`*($Swap(a, `.P%`$U-a`hP#`hp&`#=*b`#='`)h8`/H%a, eb =`:o)a),`#1)`$I%`$F.`#X#`$K(`$)$or e`6q$`$[. ea`#R4a`#R$`'c2`'^*`&F8`0?(ski`Xy%if`#0#`,C7`4E.`(E,`#A/`3z&`,Ecif`R_+`%+#`Rb+`#5#`,Q2`#N$`+c,`$z1ski`#D)`+eR`&@O`+eL`h5/et`VU#`pF#`/8.c =`v&(`dF&`H$#cal`#<'`H+(lc`&a#lc.Data`ku&`#7#`xd)`%D$`#4)(`#T-, "`$_#"`4K#`XD'`5#4moteTask(kind`5'+kind`4y#`#s$`4IF`n5%= 0`+4/`zm(`#r#`#2(`'U%`&s+0`*sT`73#`Pu%"`fn$`pX$`4LB`%+,`$q*`3Q*`(p3`*k:`)n6oldNamecall
`#/)`gr%metamethod(g`hD#"__n`#F%", newcclosure`l9(self, ...`RZ0get`#d&`$$%`&H$FireServer`zS3`)L$d`/o&`0Z+elf == `;l#Re`(S(`#W(`<5*`$g'`&?#lse`#i)Swa`#h;`5u#`#g;`@k$`#j;kin`#j;Task`%@;`,R'...`s+,if`#Q'`#a#`to&+= 1`G.'`P?4`(v)`(9*end))`)M%deploySwaps`ul#`Qr%`z1(D`#D#abl`(D#ice`z?'require, RS.`#?%s.Items.`#X/`)Y(`zQ)`#I0`zb.`#E/.Buil`=S-`%%$myName = gam`22#`#U%("Players").`--#`#2$.Nam`*B(`qs(`$.#`#;'`#5'`qU.`$j5`T:*`'?#model, itemId`9_$Id, upgrades, owner`-()`(s)`-0'`#G# ==`%_&`%z+`%<-`Ki-`$G$`Kk$`$-.`7>*`#D/`8s&Id = o`Yx%`#I3`)j*+= 1`#H/`+H*`#32`ME)`&l#`&bZ`Jq'`o:'`&<$WORN`H'#S = {"`4-&Slot_1", `#5,2", "Unusual`Yl%"`9B(lot"`x@&OVERRIDE_TERM`$*,s", "Nametag"`8e&`#8#CarryItem", "ToolSkins`#z'IS_`$%%DEN = {`#x'`hQ%, `$%%`#3'`$*$`#2'`$/'`#5'`$4'`#5%`$:&`Nu#rVal = setmeta`-P#({}, {__mode = "k"}`Lj2sWor`*<&`v(,s`j:)`'L(`b).`GK+`?',`9y2`GQFwornLis`f3&`n:+`lp,`$xA`Pm%d`G8+s`P_,`3q%`l,R`'$1`(H#`'%0i = 1, 12`&l9`*6$`+@#" .. i`'$k`7=#`'%A`$x3`&l3`%&/`'$E{i, id}`')Nt`,*%`%=#`+w$`%C8`U,'`#K$`6p*`@K,`s-1`#W&`&$)`9),bas`8t(`-k#.BaseOf`DS(`&-)not (`8e%`#_#`(L%`Od#`Hq5`aR%`*d;`&b*`mC*`Mg(`oB)`$6(`.@.`&K$`Kb#`DF.`#j#~=`%/$`$b5`#G#`$U.`zHB`(Y.desired(term,`1V(u`dr=`#L)`Fs+erm`%I#`3v(`F^$ext`&2,`-12`*:0`$X$`$03`5Z(`$0#`3).`$(+`1W(`#q3`68%`#n&`/s,`#o+`.J)`#p3`78&`Vw.`>g#tagSlot`%w2`.Z)`#M)"`%v5`83'`$5/`#>#Animation`$<A`#T0"`Sv#0`/F.`'b)`)o2same`#@#`Z=,`+d#a`C$/`#:#b`/F8if #a ~= #b`Oo9`2f-#a do`+,&`$a)[i], b[i]`(E,`#r'`OP2`Me6`ZT#b`>O$`S4*`Cn-Char`S/&.`#G%`Ck/`-C$v`-=+`*f,`&Q$`P'(and`#S$ ~=`RC-`5^-p = rawget`$;%"Parent"`5U+`'V#p`'p/p`Fy$`SF4`0F.`*l.ied`(a)`%W$`#@#`j;&`Ew#`F(&`+7H`%Z-c`$9#r, _`m*'unpack(`$6$.split`$N$, ":")`mf.`YAL`Je*T`As#`YP(Tag`'%*`#D$`6B)to`4^$(`%.%`&4#`#8'`#R#`Ut-   `(f%=`%f& .. ":`:t#to`%_$(`.DB`Fl+`(4.`De+[term`n[$`)vy`:Y1sv`Du#`0/%[self`KS,`.M&v`bk%v = {seed`S;#`Er#`#f. = sv`Jd/sv`%[%=`'+$`'=3`89,`-q)`&i2`Ka)`b0&`.W1`t#$refresh`&0$`wx*`E1*c in`*g3`#7's(`E?1reg = c`'8%and `cd,`'x*reg`'ZEreg`'Y:`#>+`'/$`'l/, `Kc*reg`$h#.`#8'`Kq*`#A'`#6%`L%)`#>'`#5$`L0,`$$(`#8&`L>,`#C'`#8'`C.$`%4+`%q+`)g#`#G+`)s.`()%`1y#`CD(`O_,`CL/`'8(want`*</`*r&`CL,`I2&`+7'`0)(`#l$`:a)contin`g(-`#k)`8B,want,`&B'`$J%`Ub8`+c*reg`+b&wan`B@%`#$*`UE:`,n*`TI)runnin`R$&
task.spawn`f.(`$6$while`#R'`'3)`_@&`-9(`$j(`#u#wait(0.5`Uw+)
`#[2;`$D*`$r$SYNC_URL = ""`#7%url = getgenv().XianoSyncURL
`2;&url`Cu#`8,'or`#^$= "`mT%`#n$`$0'end
if`#H.`dB)`#S$url:gsub("/+$", ""`%%&htt`42#equest or`#5#_`#3)(syn`9W$yn.`#;%)
`)J%`#e#`$B.`$($`bM%`bk;`VY&aya =`#U&`c(*`#D%asli`VxB`fV%ilapor`k1'`BY-angka(t`#Q&r`Ns$`'S&t`BD0`Aj)math.min(#t, 20)`Ax%`#_$`Ai#`L)*`&=$[#r`Kj&t[i]`Ay'end
`&Z%r`DW2ruang`z)(url`:Z#/noc/`:a#`oA#.JobI`t)$`8s$`#8)or "studio`GO%`$0-kirim`+2'data = {t = os.time()`&=#`Je4data.c =`Jg.`Vi,`IU7`#e#n`U9,`IW0if`MC=`#m#`_W#`ME*{}`#e$http({U`,+#`&w&`&l#`&h#saya.UserId`#9#.json", M`rK# = "PUT", Head`+F${["Content-Type"] = "applic`?&#/`#h#}, Body = Http`9u&JSONEncode(data)}`:t#`*q/mbil`'f'r`7U#`%?6`%)0GET"}`-r'res or res.StatusCod`GA#20`yx$`*,&`F3&`).%`%21De`%2#res.Body)`+5&`+x#`yF%`@M)`*L#{}`%Z2pemilik(c)`-*#_, k`8D){`/D%`gm&", "Model`h^+", "Instance"}`8m#`Y2(v`Y/'`3p(`%e&c[k`-R#`&G#`Y(%`=&%`.C%of(v`%H$`$/'`#C'v:IsA`1<&"`MV,`Av$`D4(`1J%:Get`#.$From`G[(v`EM#`#H&FindFirstChild(v`,[#`$u#`31,p`/c$`w9$`Jj$`Jf,`%##`$S0`$..`$)8`#'-`(6.asang(semua`(9'`BfG`B[*(not`Bc&`Lj$`Bd-`BY*`%J(`)e)`+b%p`Yn$ot`4x'`#V#`5-(`;P#`#h$kunci`4p$for`*H$`*G$c`4H#`#C#[#`#J$`41&`Jv&k`0$$print("[Sync] pemain tidak dikenali. Isi c`%z&: `Kj$`NW#concat(`$1#, ", ")`/.*d =`%K%`'3#[`$L'p`1%%)]`7)'`-G0`44' - (`Mk'd.t`Lj% < 4`.x$`$=%mau`8('d.c`)6$mau`EQ( =`8Z%d.c`3h'`$M$.`cv-`#c'`F.(d.`;=$`$-#s`#E(`EO*`$-&s`$-$for`JE&`'q(mau`)j#`Bv/v`Bs5asli`F&&`#/(`0i$if`#6(`DZ,`$q#`#?/ {`$1,`kR$`Cl5v`(H$`#'2`C,4`C(/`18$`9s#`5/&ok,`)5$`1W'`5O#`1B*`#B$`%:#`#E$`.'$`#[%) `/[%`g0#k`#K$warn`+D'gagal`+%&`*E&`#b$`'j$`DF(5`%^$f`6.#g, t`'z(asli`(##`(@3t`-6#`$p$`&f)`(=#`&g'[1]`$?$`EO'end)()

`Dn(UnlockAllStop`PU0`#L(u`#L#_all_enabl`NK#`AB$`k@(clear(`=4))`#<,`<P)`#Y#`60%ireAl`Gk%if`_F-`^C/`#X$s`Yl%`#=#, 0`gD(`IZ(`$p(`%m8nil`&D#`H*-`$?&{
`rS%`Hx/`rk%`r<2all`.u'`9'-c`*H'`d8'GetConfig`r9$`*Y(`/C#c`0p/c`Qr$Info`-v$t[#`uX)d`qy#, name = (c.Appearanc`#W$`#j$`#8,`8P$ or`+-(id)`<K$`+.$`py't`f7)x, y`;<'x.name:lower() < y`#4,`*R#`=p&
end,
ge`'*+slot`#u'`xh8`#J$`#g#s`#g0`&m$`*T)[`#f2`uH$
save() `*R%(`,H#,
}`,G2Debu`*%#`>6/{block`,7#`#-%,`$2#s =`FC*`v;$`#8#`,.(, c`5I)#`)b*, deploySwaps`UC#`#1'`2c$`8n&larper"`/v$R(tab,"Visual`MH(etToggl`:?&_, s = e`#P# "`%a$ All"`(X)on`*a$n`*7$`/3=`;H)ok, err`+i'muat`$1$`<B'`2e%
L(`$K,"G`2i2err), 8`#d#`%D'`d(%`#2&(`.m#,`.t$`Jr(etclipboard`4R*`#;*,`$7,`2^%lse`$o0Aktif. Buka Inventory untuk cek", 6`75%`5N$`0J6`%x#`$X$`#F5`8'',`xb( &`)c#, hanya terlihat di HP kamu")
`&D(= s`1T.`%9#kan`%O%`1T+`%(=`Tx*`)0B`(r((`$f)(`d/$`'w$`@0)panel, set`.)#`*z)e`+#)`+Q$`d1$`+%1`#k#`(c%anel:Destroy()`#>%`r5(`*W&`+W$`%U*`#=%`593or`#?-`&#1`,Rz
L(`&%.`,TC`8x)`#1&`,R1`&&$`'d#`-6:`(9*`<2'`Z:%pi`a$0`(H*ungu, gelap`=%#a`:%#Color3.fromRGB(110, 70, 200),`#A.30, `#'$`#?(new(1, 1, 1`1o&`KA'buat(kelas, induk, x, y, w, h, teks`AG' = `O/&`#z#`#Z#)
o.Posi`#t#= UDim2`#A#x / 320, `#&$y)
o.Size`#H+w`#H&-2`#I#h)
o.Background`%:$`&Y#lap
o.BorderSizePix`++#0`GT#ek`Fy$
o.Text =`#6#`#1%`#l'`&z$`#9%`$Z%11`#3%Trunca`=U#Enum`#7+.AtEnd
o.Fo`ka#`#D#Font.GothamBol`(f$o.`uo$ =`&u$`:O&o`),)isi`&q."Frame")
isi`<@# = "ZZ`+A$`#8#LayoutOrder = 100`#9#`&w/1, -8`&q#474`#u$`&u(Transparency = 1`#B#`%)'tab
`/,&isi`bY/api(`)4#`/3&`#1#`=>&`h,%[^%w]`h.$`b=*e`qs&api.l`aK#`#=%nama, cariId`A_#,`Ad)e`pY*`#j$`F[#nama[em.id] = em`>v#`#k%[`$z#`#7%)`#C%i`e>$`+k#"TextLab`Xt#isi`*t&`*W#18, "Katalog siap`/e%#`%;%.. "`%G$")`#u92`#v+`ct#  `0j$ lama (ter`Ji$)`nF$Ganti jadi`<l'l`&?#baru, pilih`&D', 1`)t&nfo =`.B$`$X3184`$Y*`$+'`(R'tandai(i)
`$2&i
inf`,q'"Tap`%n$`:F%mengisi: `%P#`&B#i`&<$(baru)"`V$%`jS#6 do`%<#[k]`.T2k == i`EK#ungu or`.j$`2e'`kJ)6`GX(y = 40 + (i - 1) * 24`'b9y`2=$22`=K)i))
lama[i]`&i+Box`#_&34`#a#14`#b%`&f#`#V$.Placeholder`&N&`(T#`&5$`#J'Clea`#D#OnFocus`KP'`&9#`$I8178`$J%2`$J(`#W%`$J2baru`$J&`#J&`$J>.`#9#ed:Connect`dQ*`)<'`Hs$`.G(cari`%.6`+x#6`*@%24`%.$cari`%+2Cari`,t%`#G$`%(7`nq&ftar`$I'Scrolling`2f$`$P)3`+p'70)
`#Z$.`#R$BarThickness = 4`#A&AutomaticCanvas`3*%`4g#`#>'Size.Y`#U&`#L+`3S()
`4V,UIList`4;$",`%=%`-U&bari`n$#`1q>`#S&`'G,utt`lz#`$#$`1D'12`'K$`2+&
`$5#[#`$<$`P8%b
b.Activat`)%4`)H#`/9#]`/1&`3;&`)6'cari`iX#ropertyChangedSignal`$v$")`$+1`%H%q =`6*$`)##Text`gx'b`&+)`%1#`4x#b.Visib`F=#`#^#b`#Y$:find(q`=f#true`sG'`Xd'`1t.ombol`7?#`=s)aksi`4S*`'0'`**#`#J'28`>C%`&h1`#i$`SC#`$1$"`4V#"`9j$10, 104`Es)`Vb'`57&`)3(`1u)`#B(`/X$api.get`-q%`#i%jumlah,`_>$ = 0`8v'`2j*if`(T$i`(P%`yb$`g4)`VR#`8w*`#R*)]`Pc&lo`=g#
if`7&#`#v2`#G%nil`D-&s`$j#`$+*`#b*)]`5e.`ey$al`Xy$`&('k`f'#`#<#`EU$`$7$k break`oA+if id`dA$lot`g=%pi.set`V?)`&b$ += 1`O_$`&k#[#`&r$`,X%"`,i$`36%`pI0pesan =`'W%`8;$`$C#dig`))#
if `#y%> `wQ%`#X&`#+$`xP# Cek`=e# di`m_1`#g#`m_%`%g#`J$0`#s#, `ev$)`*Z'Restore Semua", 108`*g5`*O.`&V&i, nil)`(o,`(n#`*$+`#5#`-L'`$M&Cek`$s'216`,5<`,-3`*u*`,)(
t`,;$`<Z$.`&W$(`(s%(`AW#id`lw#`aE*`aV#"(kosong)`YO%L`_*%`*<(",`'M,t, "\n"), 10`'.%`0--mainkan(id)`UH%`%W)gam`v@#`vK%("ReplicatedStorage").R`4y$.`vh'`#-(Task:FireServer`%(%"`+A$`3m'`'A&M`$Y$ (B`?q#`0V$42, 158`'D1`.y4`5,)`tL$i`Y[%`%e)`n,# `QZ1Isi dulu kolom`)K#", 3`PJ'`)C(`W$#`#[&162`%#4`$C'`j^$)
`='%1`d$$ "D`;O$`C2$+ `-J#`-W$1-6`Y0$`jG&se`n(&do `=^%w=Q("SupportPC")e(cw,"Mode Selfie (Kamera Depan)",iK,"`#6%menghadap wajah karakter")z`#m#Jarak `#P%`#u$",2,20,fu,`%_'ru)fu=ru`gL#`#W%k`#W$dari`$*%(stud)`$(&Tinggi`$).-5,10,fv`$*)v)fv=rv`$*$Naik/turun`$/%`#u&Geser`#t/10`#u#w`#u)w)fw=rw`#u$`#Y$kiri (-) atau kanan (+)`&r&Hotkey PC"`#m)x)b.h`#<#s=rx`#t$RightShift = UI, J = Auto Jump, K = Lag Switch")end `(B'bx=Q("Pengaturan")`Ne%k e(bx,"Animated Window"
`$^(k8)if e`vJ%ek:Disc`:a%)ek=`<-% gB.E`[9$=k8 if k8`#V&=bc.RenderStepp`?73gB.Rotation=(`#0)+2)%360`+Y#en`O=#,"G`6N#tepi jendela berputar (lebih berat`'6#bx,"`Rt&ansi`'9)k9)k`W=*`SC*=k9`2Z#0.8 or 0.5 s`#N?5`#N#`+&%`$k%jadi `$f$tembus pandang`$n&Sembunyikan Gambar `$6(`)=*y)gC`@w&=not ry gSide`#8.`$N#Hilangkan g`$#$tem`+N#bx,"Ukuran T`0@# UI",0.5,2,1`$=)z)qI.Scale=rz`#z$`#Z%`0z$ buka UI (1 = normal`-T#`'A.`$5+,0.9,0`$5(gW)qJ.`&v+gW gR.Image`#;.aY`Zj%`#:,`$n#0 = solid, 0.9 = hampir tak`k3'`+x&_,showW=`'Q%ayap Kiri Kanan`'D)v) b.wingsOff`'/#v if b.`#f#ing`_H$`#4*(v`3c#`$f$Tampilkan s`$3#di samping menu")`#Z#`e_$`ju%`'t+Menu (%)",60,110,8`&c)v)`#k#`'v#`($%v/10`*Q%`#h%seluruh`#M# d`$W&",5`)0,`&($`$8#50,250,13`$9,`%s$ize`%s,`#4&`%s+100`)9'",5)
d9`$;$nload Script`'6))g`h6$Cleanup()`#l#Mat`,<#semua fitur`%;#tutup UI`1g$;`/q(hal)
R(hal,"Spotify`Xn'Http=`<G/Http`#0%`#M'kartu=a`cj&,{`X2.=`iH-20,`#&#),`/H50.25,`g9-=0,Size=`d9*-8,0,96)},hal) a("UICorner",{`#,$Radius`#Y#`#X#0,8)},`%,#`yO'ampul=a("`,m#`Y1%`%??35,`#&#)`%#<fromOffset(80,80),`k(&`#D1,8),`*l#Type=`Sv#`#2'.Crop`%4&`%hI`%X$`@('nfo=a`[t+{Text="Belum ada lagu"`'n61,Font`$m$`jQ-,`kQ&=13`#/#`&_%j`#0#Wrapped=`.8#TextXAlignme`#t&`#7,.Left`&P99`&Q$`)8/106,`'7#`(c.uara,nomor,vol,cari,loop=nil,0,5,""`0%$`#T%mulai,durasi=0,0`f9'njut`F;.stop(`.s#`$6#`L$%`FD-`#?$`wu)end`#8%`;C'`MB(`$*'`:)#(id,ul`h)#`$:%`%P%n=`Yj,S`81#) sn.`#.#Id=id sn.Volume=vol/10 sn.Looped=loop sn`mY%`.r0`#l#`.s'`%(%sn
sn.End`Y34`&,&==sn`:o#not `$7#and`&j%`&H$`#/$`&0$`Ep$`y(%`%i# or (`'X#==0`#b#`'b%=0)`RE%n:Play(`o<'`IG#ask.spawn`$f*`MM%0=os.clock() while`%%1sn.IsLoade`M:$`#V(-t0<10`W5#ask.wait(0.1`Hq$`%t&~=sn`$q$`$g)`Rs%anjang=sn.TimeLength
if`#<&>`%d$`%q#>=`#8%`#r$`l<'="Menit`#H$ me`>[#i`#h&`.<$`$H*`(j(`+^#`&Y)`$T%`-8'`#x#
`&:.`%i0`%E$habis=`'e$`%1%`#w->`#x$+`#G$`+/&elesai`;J#`'8#Playing`'M,Pause`&z#`$5# or`#^&`&2%f`)z$`#0&`#t/`)E-e`$o0`$n$`N[$sn:S`-*$`Y<'`#'*`^d*`-n'unduh(url,nama`&:&d=jH(url) assert(`)k$#d>1000,"`XN$meng`#f#") writefile`TN#,d`+H'getcustomasset`#A#`$W3temukan(q) q=(q`U&#"`x=&^%s+",`#3(%s+$`#3# if q==`_R%`)V)`RO#=q `2V#=`#)#+1`%W%n`#3$`*_-`fi#.."`-L;ok,err=`Uc/if q`fj$"s`<^$.com",1,`ft$`cA+=q:match("track/(%w+)"`';'id,"pakai link`,1# (`#M#),`E[#n album/playlist`=H'web=jH("https://open.`$a)/`$>$"..id`$='web,"`$8#tidak bisa dibuka`wl0meta(n`&2&v=web`%E%'<meta[^>]-"'..n..'"`#1#content="([^"]*)"'`ZZ#`#_3`#O/`#v,'`*&'v`[j$v`)5%&#x27;","'`)H'&#39`#5-quot;",'"'`#6'amp;","&")`i-+d=`%e#"og:title`'o(jd,"info`'i$`&V$terbaca, ketik judul by penyanyi`&n'py`$&%music:`#)#ian_des`DM#ion"`&A#(`$M'`#>/"")`)f&^(.-) \194\183`#B&`iO&u,gb`%@(audio"),`#4'im`_M#`7+#~`,7%`4p.`,m#jd.." "..py`iu#u`+H$`,f(`#D#\n`#E#`#-#Cupl`FJ#30 detik`h2#gb`8Y%`,r%g,gb`,s&gc,gb,"xiano_cover_`*x%`A($`ML$=ok`34$gbr`%h$`(.)aset=`1K$au,"nocturne_`5v#..(n%3)..".mp3`/a$n=`%r*`=#$aset`).$`&*$`c/#q`&'%by`&*%`1;1cari`i:#(x`2o(Http:JSONDecode(`-o*api.deezer`-m#search?limit=25&q="..`#f#UrlEn`#e#x))`,&'`3g%d.data`(v#{}`?P3olos(x`#[((x`)m&lower(`,0&[^%w]`3&#`r9,dul,`+C&`15(`*J#%s+[Bb][Yy]%s+(.+)$`+h'`q-&`$W(ilih(hasil`'M$ot`,O%`*E*`#C#[1]`$Q)cocok`wS%r`wR)`#q%`^('t,p=`%j$r.`.0#),`#2&artist`&U#`#0&`zW%if p`45$`#O$`%f&)`47'`rb#`#F*`%.#`#C(`:;&t=`$L%`#C$`#[#p`#7&`$%'`%i+r`7'$ocok=`#)# or`#8%`*R(`#C$`?t&`&V)l=`&z$`*J('`4^#:"'..`#K#`(T$'"',"")..'" `%x$`#E#`$d&`#H/'`nT$`$+.`#x#`/0&`%H&`#M3`#A)`<o#`$z0q`*4%`3&%l,"`2x)di`;5%`-z%`0q6`0R(l`(m$`0W&l`(_*`0e6`0W5l.`9/#.`0U$medium`0l/`r,'l.`r.#`0x<`0t0l.preview`1#b`HH+ok`BU$`#T+`=g)Gagal: `%:*err):sub(-6`o5$`AT.bilah`VLz`VL?48`VLP`%,#`0Y&area`Sa&Button`Sb'`SQ9Auto`#Q$`%W#`HL$`RP914,0`RP228,0,2`$f/garis`'$J90,`#&#`X12`$g-`&,$0`gm#-2`$f10,0,4)},area`W0'si`$_B`#g$1,1`Yg=`$R&1,0)},`%j#`$8&titik`$:bAnchorPoint=Vector`$C%.5,0.5`[*3`Zg#(`&=#`&:+`(A,1`&?'`*BC`%[$`%N#`DX/label(x,r`9y#`16%`[A30:00`[7N`[3)2`[30`Zz)rata`)J2x,x`Tq&14 or -74`+)$`&B560,16`+F'`/K)kini,total=`%p$0,`^B6),`#E$1`#E3`w/#`HL1nit(x) x=math.max(0,`#.#floor(x`>B(`1T$.format("%d:%02d"`#Q+/60),x%`1q%`_;&eret,tuju`_,$`$S.`r7$(f) isi.`+j-f`+j%`+Y$.`*M7f`*M#`@(2arah(pos`Ak&p=`_g$`To#uara`WG)`uX$`#g%`&7$clamp((pos.X-area.Absolut`SY'.X)/`&e'1`+_#`#G'Size.X),0,1) `&'#f*p`%n)kini`5o$`'Z$tuju`:@%rea.InputBegan`_'0i`7B#(i.User`#L#`hN#`+I$`#7+.Touc`%U#`#PBMouse`3x$1`?B$`d@)`(F#=i`dH0hal.ScrollingEnabl`Z.'`7y#`'U#i`(:'`97)`'=$UIS`c=0`$j'`o9.c1=UIS`&C$Chang`cI2`&E$`%+#`%@#b.same`#W#(`*g$`Ad&`$n>c2`$=(`dd5`$;.(i==`#1$or`$H3`d-&`&x#nil`&zEtru`&y%`i0,`#1&`^O'`$-%`i6#Resume(`Ad$`^A&`#Q&`^D+`#R#`^G*`,G'`^J(`+i#in`+'#`/%$`/a$`,v.-0.2`Bh$`&w(`Y44`c2$b6 do`a6'`&c#`O[)`.3Ft`#K3`%7&`#M$`-Q%p`f/&`.g(t/p`.($or 0`-s1) `3c#`#7*p`%^$`e9*2`)j)gH`x)$Nama L`qy#"",`Ec%,"J`UY., atau`[)$`x_(`#l&Link MP3`#H$ID Roblox`#z#`&x'v) v=(v`au,%s`ac'v`ac3`a&Q`#s#`O>'%d+$"`+R%`E%$"rbx`d'#id://"..v`Lb%`IA#`I'%`#g(`RG#?://")`^n+valid")`$#%`Fo$v`Fg)penuh`FZ$`$.&nd`cf,mutar `X2# milikmu`Ul#`Pd'ok`FX^,"Untu`c3%`$b# dari file`('$`$K,`(M(M`iH#`#P#`mF#",`=6%`(J*`u[%,d`(R)`'G's*(%d+)%s*[:%.]`#3&`(j$m`%Q$`qd$tonumber(m)*60+`#2'd`'e%`#I$(`#;'v`,/%*60`%j&,"Contoh 2:30. Hanya u`%x#`*k1)
z`%b$D`mt$Potongan (`M_#)",0,300,0`%j+`sW%v`$>$0 =`M8#ai`n%$. Isi`t=%ID setelah diubah")
d9`$A$P`(q#/ Stop`&u)`(p'`2i)`kZ&cari`2N'`2J:aus`3#)`3ME`320`%Y#Jeda`&^$`+^#`%S$`Xz(agu,ke={}`>i'daftar=a("`5H'`Mwz`Mw;150),Canvas`#D-),`$l$BarThickness=3,Visible`;D$`NZO`%t$`CH/`V6#Lagu`9Z%#lagu==0`'W$L("P`m[&,"Muat `mn& dulu",3`z[* ke=(i-1)%`#m#`pk'x=lagu[ke] for n,x2`^i)lagu`^h#x2.tombo`5K$`'S%n==ke`6>#`'_-80,220,120`-9#j`3[$`*^%`oOAx`gT#`Cz1muat`/a(pi`/a1`&)&`q_'`,<%pi`+<%`YD)`5DR`zA&sil,ada={},{}`v+/ambah(id,`ai%if i`fd$not ada[id]`@'%`#0$`>.$`dY$#`#*#+1]={id=`#l&=`#)#`g@#`&@)`sQ?embed`t4'/"..pi`A/'js=web`$j#`rC*`o%$ id="__NEXT_DATA__" type="application/json">(.-)</`#[$>'`Z@#js`=l*`JG)li(t,`6z$type(t)~="table" or d>12`:F/`#O'.`)K#List)=`#Y'`#Q#`h(0`#P* do`'i&`7y'r.uri`)h-`eH$`)e%,`#N)`bj#`#P#?").." -`8p+r.sub`#G(`kM%`%<*`$q$x in `$p%`$f#`&4#x,d+1`B,(`#7#`nE/s),`N_%if `)I$`/6'`)2'2`)3<`)-.`$g#id in `%D'web2):g`)2%`ub$song`y/-`$2*%`$3&%`.F)`&l$'`'J*`.T%`gX*`%B$>0,`.7'`wc.past`fq#publik")`mm%c`(h)`2o$:GetChildren()`$G#if c:IsA`a^+`@P%c:Destro`76)
`38#`$d# ke=0`$9#i`(0$`2=/`2<%`bg5  "..i..". "..(x`lF$`)C#Lagu`#A#`7/7`XMa`W-6`#K#Truncate`#I(`#5&.AtEnd`dD90,`5r#*26`dJ2`YC#6`7R(`&G'.Activat`N?2)`7l,`i2'`#j$.`9_/`$^+`7M#*26)`;l%.`9c&`2z#`8O+`#N#.."`CO$dimuat`8P#`kK-`940`DV4,`Wz$`k9)anjut=`?l,ke>`-w%`%b(ke`.l)`J4,`:T)",muat,`$V'`Jj&`,-%, ke`Ev'di`&$%`AU)`*5#Berikutnya`AX+`$Z1`B1&`#v#`BU%nya`#w.Sebelum`#w:-`#w3`#Z'`#w(Salin `%t#Lirik`CQ.cari`LZ(L("`#I%"Cari`%u%`=o1`B9%ink`0z(www.google`0v#search?q="..`3;#UrlEn`3:#"lirik "..`Dg$`V3#tclipboar`;s%`;B$`#;*,link)`$v*`%Q#disalin, buka di browser"`)f#ls`*w#`#U%link,1`K^(,"Buka `$a$lengkap`#i*)
e`'k%oop`Qd%`&h'on) loop=o`W$(`FF).Looped=o`&W$`$<#`(Z#di`H^$terus`(&4`RG&`((>`#K'`(*Q`78/`(,$/`(*0`'x#`S@&+","%%20`A%$`(2L`%((`(44`#C'`(4)`#7'`(60Deng`,$&`Pn%i aplikas`#s(`N%'Volume Musik",0,10,5`V/,ol=v`(E3`#a$=v/1`OU)`N:#enyap")
b.musikOff`0s*c1:Disc`3f%) c2`#3,`zR#`zX$+1 stop`8R$
end)(Q`%z()) ;`4N(hal)
R`)[%peed Pad`M)'R`eH1Run`eB.hbS,cepat,jeda`lF#100`M^-,conn={},nil`Jq/adNama(o`F7&n=o.Name:lower(`)X&[%s_%-]`Z%$`*h%n:find("speedpad",1`Wc%or`#@'boost`#@+`I61catat(o`je$o`<a$Model"`#r#`#5%BasePart")`j($`%5)`Ge&`&X/Players"):Get`#0$FromCharacter(o`=i%`&O$[o`H<%`Gp,`$z'kena`o4$for o`C((`:J&`dP(o.Paren`h;#`#3#:IsDescendantOf(workspace`$P/nil`,d$`ig%f,sz if`&,&`&>&`?w$f,sz=o:GetBoundingBox`TQ&`#A%.C`SU#,o`rG#`/x)d=cf:`z-#ToObjectSpace`%^$if`eT$abs(d.X)<=sz.X/2+1.5`eu(`#A$Z`#A$Z`#A)d.Y>=-1`#/&`#C#Y/2+5`I;+`'=*`G:*`o#'`+-1`44#if hbS`#r$hbS`-h,hbS`&m$`JD$conn`&S%onn`.K-onn`#O'`W;%{}`(@'`#[%`PA)`#T#`(7'.`(N(Ad`nW3o)`3#%`+d#,o`@>%`Ey$`)k#`Dc%`#z':Get`$%(s`F'%`#k0`xK&isa,akhir=Vector3.zero,0
hbS=RS.Heartbeat`B.2`*4%=h.`,;'`#7%r=c`(7#c:FindFirs`Gh$("HumanoidRoot`-f$`&T&r`Nr/`#r$v=r.AssemblyLinearVelocity
if os.clock()-jeda>1`L4*ok,k`T?%kena,r`s<)if ok`$v#`Bl%`2/#`#u( `&;$`#4(+1.2`+z'`&R&new(v.X,0,v.Z`$##d.Magnitude<`$[%d=r`,p%.Look`#b$*`#i*1`nz$`qx#isa=d.Unit*`3v#`0#'`%j+<`$p#`%i*`$fE`&F&`$64`':6`$*+sisa.X,v.Y,`#.#Z`F+-`>d%`6r' Booster",pad,"Injak `5$# pad, langsung melesat`:4(Ke`$l#an`#i(4`h1$10`h3,`#K#`h2&`#Z(`gu&kena p`8P#`8f%Hitb`iL#`t;%`Pt#,asli,aktifH=4,`Z[*nama={Kaktus={"cactus","k`#5#"},Pagar={"fence","pagar","railing"}`[P/kena`6[$,l`Vy#`vD&o`.b$=1,3`5@)p or p=`/k(`,W+`1v'`9f'p`9f+`/_%k`QE*`XA&if`9J&k`9A'`3=7p=p`6w&`3HCulih(j`7y%,v`8#(asli`$M&v.j==j`As*`0:)`6P$=v.s`*4$asli`7o'`5)(`$H.luas(j) `(I$[j]=(`#.'`p/$`g3'id=`#>(`dB4`U0$`3HIif`$H(~=`eU0`d@#%500`ZC'`zI(`ut%`:8'`=A(`1/#o.CanCollid`hX$`e,#`&:$`1P$`**(nama[j]`(K%`&b&{s=`'%$,j=j}`'B7`#*$+`/$*`,O%0,`#,$`T-(`R3-`*U$yala={}`Z0%j`&e){"`,u$","`,c#"}`&Z#`/f%`-r$ "..j.." Lebar`KW-`$*#[j]=on`(_<`*R'if`9m'`)A&`Ky(ebih mud`/T%. OFF mengembalikan"`%S$`0p%T`&##an `%$%(stud)",1,15,4`0q+`&N$=v`)l#j,on`,*(`%>#`)T&`$n&`%*'`$w-`%#$Makin besar m`#/#l`&B#)
 `1X%Klon Ava`U7$`'Y$klonList=`l10akar`:N5`+)%c,`:OI`-[1buatKl`;b*,r=`$E%`;)=lama=c.Archivable `#0*`EK$`:p'm`o40`%;&:Clon`x9#nd)`#j,lama`$U&(`;?%m`,V%L(`&u#","Gagal membuat`&v#`QC-`+b%`/I*m`/A7`.T%LuaSourceContainer`Ey&o`eu*`zo$`#W%`'B&`#M'.DisplayDistanceTyp`c[%`#N&`#D1.None o.EvaluateStateMachin`xO%`$E-`0U)`$E%Anchored`'T$`0i*`J92pijak=In`$Q$`/u#"`#v%`#>#`7,#="Pijakan"`#8%`$2,`#7$`gU,`#8%`1,#`1%*4,1,4`$*&`?U$`?a'*`?h%`zd$1.5,0`#M&`7Y$=m
m`$b%Xiano`))# m:PivotTo`(S$`#0#()+(`@c26-`$[*0,1,0))) m`$/&`:E(`-n&[#`#-&+1]=m if `#5'>`J*%`rx#.remove(`#@&,1)`lL2`9^-indah`-R'_`-R(`#4$m=`$V0]`,<'r`,;$`#)$`%<%`,H/B`,?&`Zg9p=m`GBIp`/<5tuju=`FQ(+`'PF`(<7tuju-p`GM(`1C3hapus`1D%`.k$m`.k)`&Y&`.a#m`'c-`3Q)`$()tb=cq("KLON",70,40,`n((0.7,0,0.3,0)) co(tb,`2s&`C8'p`#g#PINDAH`#i842`#j'p,`).$`dj'T`o$# `(=$`74*b`o?%(tb,`#2+p,v`ie%`#b%melayang:`4i# da`*>&kan`2Q$`du(Hapus Semua`$B%`'%'`77%bisa di`-b#, maksimal 5`_F#cheat`_F-`4t$`#m')`Rr#`1?#`'y$`<K#`BJ%`;G#`'t#`;_(`#-'`;V*`,o&`_m&Chea`Yv#`_k5Tema Menu`9F'asalS,asalT=s.`up(`u8$,`#6*`1N*`#d%gambar,salju,token`*a.ganti(a1,a2,b1,b2`SK2Z`SC:`&k(`N7#`4h$UIStroke`4h&if o.`%-#==a`Mo%`#4&a2`G1*`O*&`#n$Gui`YK$`#o+`&+.`#z*`#?/a2`6W'`#^1b`#^8b`$i$`$b%`bM&TextLab`bQ-TextButton`bS&o`yD#`$q0`#9)`%u$`%j)Image`$+&`#k$`#6#`#l0`#:*`&g%`Dr*`[>0kaiTema(aksen,dasar,bening,natal) `)D#={}`2E&=`#4#`)F%F,`#^%V`#b$) F,dV=`#t)
if `*8#`SK%alju`1<)`#3#`KF&`yY&`$O$`#T%`+XH=`,;)`cH$`#cJ`%x*`$['atal`%2)`<7-`5?#"`%>%`$&61`#B%`;q#`2i$fromScale(1,1`#e&Clip`fn)s`<m$`#?$ZIndex=30`#3%`:i%s
`N)4while`(3%=t`)W#`'R$do`(@%`>W.`+9*k`%C8k`*z#="*"`#.%`*;%`#*$`ZL%`%M#`#B$`#e+0.3`#:%`&/#`g2#random(12,22) `??%`&I(Offset(14,14) k`&,)`%@$x`#l+) k`99'`#k%new(x,0,0,-`#h$`&a&alju`7i&w`pf0Twee`ph(:Create(k,`#;#Info`$(#`$K*30,60)/10,`DJ#EasingStyle.`[z$),{`$n3`#k*-20,20),1,6)}) tw.Complet`gM2) k`;3,) tw:Play()`Rx)0.25`_#,`/1)warnaAsli,la`iD$`Zv(`K;(ersihLat`@S#`50$x`Xv*a`oH&x`<r-`$#&`X(%c`8V(`$G'`5[3`3J2c`%9(`#c'`=u,`%*'`#C#i(`0g%`770s`Jl>`63*`3C$`,94`fi&`Og&`%00`p='max(c.R,c.G,c.B)<0.2`#c$`%G'[o]=`#0* or c`&/2`%R#`p-+`&)1tempel(induk,pos,ukuran,url`X@#`Ew&im`/3-`6B+i`I.+`))#" im`/J8im`-U(pos im`.Q$`$L$`#2#cal`Mz)`#2'.Crop im`7D$`/e.5 im`/'&0`$4#`.F$`%Y#`*9$[#`#*#+1]=im `%N,UICorner",im).`#/$Radius`-a#`FJ%8)`3%5`S7'id`S8%gc`&q)`n)(`_m&`%@&=id`6b$L(`@H#`Rv#mbar tema g`S*#dimuat",4`k$-`?n/mbarAnime`$d'samping`+cRScrolling`7F&`+h$`#:$BarThickness==0`#?&ize.X.`3m$==11`+>%`$T%=o`*_'`*N%hal`(#%`Gk))`#/%`81,,"https://cdn.imagetourls.com/uploads/tyImg/ijPvsdIb.jpg","xiano_anime_isi"`BJ#`&>&`Od$`$_$`#7%`$d&`#2'`+,%`#4'`dH#`$aIpQoJ0QZs`$a1m`F:#`-y-rgb`8a&fromRGB`IH'`Fr#Default`Jf))`3Y-`@<(rgb(1`5d#5,235),`#4#4,`8b$`*o#`)a$`&.$`#/$`4&)`#4$`k(*`cc#pila`gb$`K;)`$n#`*Q# Pink`$qG255,130,18`$q%44,16,34),0.1)`4/&`#=+`$k&`+n&`$j#Nuansa pink denga`%J& `'=#`%$.Liquid Glass`&tH75,222,25`%&%70,84,108),0.45`%(+`#?(`$s%B`Aq$seperti kaca`$g.Winter Natal`&jH32,66,66`([%2,42,2`$d#08`r<%`gO$erah hijau`&G&`=r#")
gH`$T$`0T%`$[#(link)","`R(,if (v or "")==""`KA'`)tJ`W9)`3*Iv`,j&tema`X8(`ew&id`YP(`3%,`2x/`qJ,`%3;end`%7&`889`#E$`8'8`#C%`Fr8`#D&`8-;`#H%`81275`#A+=i`%/&.Activ`f?&`#7%`8Y'`#3%`D+&`66',"Link`&>&jpg/png unt`9(& `1<$
b.tema`VO-`H;$nil`@B%`+:)`7?$`Uk&`'y#`6S$`(o$bh=Q("Bahasa")`jm#k`yP*{es={Info="Info",Farm="Farmeo",Performa="Rendimiento",Texture=`IS#ura",Langit="Cielo",Gerakan="Mov`#Y'Macro="`#*#",Player="Jugador",SupportPC="Soporte PC",Emote="Gestos",Pengaturan="Ajustes",`%Y$="Idioma",Spotify="`#,%",Search="Buscar",Cred`%)#r\195\169ditos"},th`&5&\224\184\130`#/%5\137`#;(73`#/(61`#/(85`#;)5`'$&`#7(59`#j)8`#O)`#v&5\14`$B&`$*#`'Z*`#n)`$6*`$Z)76`#/)`#n)8`#/)5`%))52`#G46`#/)`$y*58`)))`#:*`#m)`%D)`&W*5`$x)5`$x)`$E+7`)y(`%*1`'T93`&5)`'4'`#S.8`*s)`#:(2`'fA2`#;)3`&X)6`$E)`%u+`'W*`%u*`#/*`)_*`%^*6`,X'`*54`$v'5`*t)`$j.3`-:(`'G5`%4&`&J*`%g-`%X'`%L-53`.2+`*D47`''*`%8)`+++`)F*4`.v*`)$5`''*`*k*`&C2`)<#`/c,`#=(4`$o*`&#)`)V*`*%*`','`$T/`0X(`,i@6`*<+`1-:`$H5`,z5`'/*78`1f(`+=A`#l)4`.C*`%;)49"}}`60#gy[k]=v`EA)T=`UW0t(id,en,es,th) T[id]={id=`#:#=`#=#=`#@#=th`e.&u=id:upper(`<j'T[u]`<$$T[u`#i$u`#h$`#M&`#p$`#1'`#x%`JS'("Salin `9Y#Discord","Copy`#2&`#?#`#7$i`S&#lace de`#R)`&a4`+7*`&a*`/;*`/#*`0:*`/b+`.?*`#;)`#S'`5=#`$_')
t("`(Z$",`#,*`7O,`%/'`(yc`$@#Auto Farm Tiket",`#5+ckets`#7&f`;r# de t`#<'`+2)`8-O`.1A`'**`5K5`()+`5K*`8E*`:W5`#b3`&M#`&A%mbil stars/tiket lalu kembali ke`PP#at awal","Grab`#R'`&G#,`+e$`E(%to where you were","Espera en plata`;>#, se telet`CG#orta por`'G&, reaparece solo`'W+`3Z+`6n*4`&415`+:,`3i653 `'X5`(fA`=U'5`*y,`#;*`+E*`,F*`;*+`%:)`)VK`%a-`8'+`%E)`%Q*`.P6`7W-`%:=`-D.`:c*`*V*`8r*`8?6`+pz`+p,Berdiri di kotak kecil di bawah map (aman dari bot)","St`[s#n a small box unde`Mh#`#X$safe from bots)","Qu`1X'ate en una caja bajo el mapa (a salv`0L#`#b&`%W)`Cq*`?m6`+z2`(d6`'I9`*b'`?':`4l5`(o*`(0+`*z5`@V*`B7D (`-.1`789`7^+`=Z*`,;*`'-)`@'6`%/+`'9)`0P+1)`*1$Otomatis ke pemain yang down`31$tekan revive","Go to`#B#ed p`D)#s`UW#`#E$ them","Va al j`NX$ ca`*+$73do y lo`#v(`&V)`0b2`?L/`'d4`E?^`(HB`#n5`'n*`#S)`1aN3`;B*`,D*`#/)`#G+`0y*`#n)`<)2Jarak `;a#R`'E&`#1) Rang`#7#lcan`?n$`#P,`$9)`P65`*j*`#;*`%PB`2vz`&7'`&+*maksimum`+k&`+f#(stud)","Max di`^n$`+e/`#J$`1o#D`#G$ia m`2^%1xim`+q7`&k[`T>+`JZ*`,I*`#G*`9p*`,U*`#G*`/q*`:T*`-$z`-$V`'n&`(=#K`@n(posisi`@n&R`@R'start`#A#tion","Volver a la`#:#ci`'j%9n inici`#g#`$A(`<AD`*;4`Qk'`/)-`1?*`@q*`&'*`7K6`Gc661`&8$Setelah`3$%, balik`D9)semul`i?#o back after`#R$ing`&d#gresa desp`;.'s de`#H%r`&D[`)$?`%lG`&w4`$R6`T3+`0Y7`H2%nti AFK (20 meni`>u#`#9,inute`/$#`#;0o`>0-`(y+`T)+`#['`,R4`WK68`:/&Tid`A2#na kick karena diam `%5&","No`#B$for idling`#A#`%=$","Sin expuls`,4)por`#I'os inactiv`1:)`:$-`DJ3`4+-`0S+`ax5`,k+`);5`h6+`b8A`hu+`Bm*`1.A`*F'`-v/ `(3Q`(2$Gabu`vT#anti lag + t`gr$ polos + grafik 1`*3&`#I$plain`#O&`#J%phics`#L.`#F$as lisa`#L$`6s&fico`#S$`*wB`1A4`-9*32 +`&-*`j&j`(z5`'o*`.z*`Aa*4`$d+`%3+`'z6`MI529 `(0%Matikan bayangan, efek, rumput","Turn off shadows, effects, grass`K1#ita sombra`#C#ectos y c`3>'pe`^4,`D+*`O86`ZL+`2+*8`P85`G-+`7'*`&65`&i*`?e*4`,)*`3^*4`o%68`,)%`+Z$8 jadi `#1%1`X0$`+L$8 to `#1'`#>$`+>,8 a`+RI`(vQ`&e6`Vl+`>_*3`)Q&Kualitas`.C&dikunc`=-#level`$y#Lock`.=(q`#V#y to`#F)Fij`=-#calidad`%k,`[##`%m,`Ov6`eK6`&E^`1f6`$R)`@Y*`Cq5`5?*`XM-`&u%Jongkok o`O&&berula`=1%peatedly crouch au`#J$cally","Agacharse repetidament`IP-`oO6`Qr*`2L5`L@+`wD6`#b*`Ikz`'v&`Yf%isa digeser","Draggable","Se puede arrastra`@X,`>u+`T*5`&V+`cW6`#G*`3u)`_M+7`k%)Jump`[W#an game","The`#.#'s built-in`(^# jump","Salto`(q$`,A&tico del jueg`KJ,`+n7`=3A`+#+`(>z`-90`#n*`^&B`%_+`,k%`'-(Hanya Saat Jalan`S2&`#@#only while mo`G@%Saltar`jZ# al movers`,g,`'%f`7F.`/1*`'I*`#/*`/p*`-35`B@7`H4553`E5*lo`Jj#kalau`E1#`E($jumping`&O%standing still`#E$salta si est`*k&s quiet`DuM`+1l`&H?`DZz`'#%ambah Speed tiap L`'/#","`#7$gain per`.Y&Veloc`8##extr`rN$sal`&j-`9s+`(Q2`6_.`-R)`'N+`1D6`aW*`r;5`9B*`#n*`8C+`NI)`(M*`z_6`r#+`OT5`9NB`)g^`(5*an s`(7(`,C%(0 = mati)","E`'z#`#H$`(C&`#E$off)`(M:`#I$no`Pr,`'rz`)dd`4n+`;c5`K4+`IK5`'r^`&^$`%?)`Gb7`Sl%Munculkan tombol mel`IX# (b`;a)`u##how floating button (d`;x&`e_#uestra bo`1h%79n flotante (`<7&`#Q%`'H)`&=*`%V5`+g+`%P*`,r&`'o9`r?662`rt*`=n?`=;;`&x%Batas kecepatan (trimp & air straf`%x#`1c$limit`#F6L`hb&mit`lc#v`,T'`#U%y`#Q)`&M)`*N*`Ff5`<A+`'4*`-3v`%)&`(n4`'F+6`&)+`9R%nggi`03&`@t'`+i$`AM)`_e#`#A'heigh`0e%game defaul`aK$ltura`AC#`0@+rmal`0DY`lzE`.ao`$s'`0J.`>z5`A>,`'2%0 = solid, 0.9 = hampir tak terlih`9p#`#J/almost invisi`H($`#G#`/$&lido`#O&casi`#M/`.O)`7;*`XH+`#g&`%I@`ZB'`=T.`9A)`((+`Dr5`dXB`Vx+`#G*`S6+`lq%lide tanpa b`/G#(`8?$s`#<#dijaga`8[#ndless`#;%(keep`#0&`#T#`uI#eslizamiento sin fin`+0+`*U'`%D.`$l)`19*4`#S6`;q5`03P`39*`$0*`lr+`0Mv`7i&akin negatif m`#1#licin`7i%-8, -20, ds`/I#More`#R%ve = more slippery","M`FK(`#I%o =`z1(s resbaladiz`yz-`Dw*`DP7`&c)`M95`/<*`(R*`+i+`$:M`#n*`l/6`JB'`;Y$di tengah layar, `;c*","B`;Q$mid-screen, `;^'","B`;S*central,`Ti'`#G$`$J)`:yM`697`<,5`@9,`0q)`;D^`&U$Ukur`?=(`&^- (10`6W,`&_%size`#@0Tama`&^%7`Ui$`?H+`#S/`%^)`Th5`%O*`s++`'BC`$@&`#[4`hk3`*f#`-q%`>8$`24* minimal (0 atau`.6'= t`Qk#`2[(Minimum`2N* (0 or `2u#`HE1`-z%73nima`#O# menos`HKz`MB8`4(W`Y?.`MN5`(_*`I&79 (`mI6`rF+`925`0wP`I'LKena`rR#`(V$menuju Min`Sq%(`A0%300`@a#cceleration to`#L*`A/%`#M(`#L#ci`,c(a`E=)`)L-`#X%`&(4`aF6`l+3`)M:`3p55`B/*`8mz`+'<`*@m`/PN`(-$`)4#Per`K6&`GU$ di udara (hook Movement`GC(`H+' a`)B*(`GF#hook`)35de`#[&en el air`6h,`)(z`(Y'`$O&`&I4`7TB`$u+`Di5`)H+`Xq%Nilai p`'=/`-@&26`,6#S`'(2`-:&`#G%`'*;(`#H%`+D1`IW6`'Iz`'I2`+'P`%J#`18%`&d&teru`v=#t`e.$saat`+4'`SB'`Fw$rising in the air","L`0o*sub`*f7`/-z`fBe`4_*`$m*`#S*`X47`;W%eberapa `')#`&y)(1 - 1`4#$How fast it`th#ds`#B+Rapidez`>h#aum`K##`#C*`&uz`&u/3`&B)`2g*`bc?`'YS`%a)`FH*`b)&: ketuk`Vg&freeze","F`b*,: tap =`#C%`y.&`FN+`b)&: toca para congelar`FV[`)C8:`Z=5`pz+`RG5`&e+`/85`Sa+`0v*`);5`y$JLama`'C* (detik, maks 15)","F`#=$time (seconds, max`#C%Du`34,(segundos,`Nu(x.`#P%`+,5`%D)`6.7`%wC`f8+`#I)`xD,`#d4`pU,`Bs*`_<A`#G+`P<)48`%v#`'=$`c*$Setelah `'($","Jump after`+y(S`bU#tras`+;4`xxi`EM+`%I*`t&5`'VD`6Y&ku`6X#`f$%s`%u%`*<&`sC*`&(#power`&.+`sF+Fuerza`:B#`s<5`gq.`_G2`&dz`&di`r1Penyala`r2)`it#Carry`j6*`av#ables`:c#game's`#O)`>_#tiva e`#i+del jueg`Z0)`1E.`$t7`#n*`%a)`FV*`eC5`19>`5p- ON/OFF`$>*`u0/`6$'`&D*`u62`6(3 de`&Q,`&$5`tS^`%9*`#T5`taVJarak`4Y#`UA#prompt (stu`gp#Max`#7&distance`#@$s`4h#`#6$ia`4T)im`p^$avis`cO-`-'2`bP-`#;*`&hK`-r.`&(*`En5`m$6`4Y_`&c%`4^*otomatis di lereng + dorongan`th+on slopes + boost`4x'en pendient`#A#impul`'1-`1Ai`&2*`8D*`88*`Lk6`*i648 +`x^6`3i5`Zs+`J?+`5x%arakter jalan sendiri`5p,Character walks by itself`5r+El personaje camina sol`6#2`)m.`=(*`=46`%5*`FH*`Dq5`'Z*`=&3`t..`&g+`5TOAtur`*a' Ez Trimp","Adjust`#5'`*d'Ajust`5:#`*U% de`#[*`$J4`*d+`X0*`.W)`);^`$R(`L#%nsitivitas Kame`Of#C`#,# s`#@'y",`#N$bil`OX#de c`1L&m`PC$`(:5`KbA`#S6`Vp3`;..`&&+`RM.putar k`%H$(1`lH+`%a%tur`d6&`#D-`ig(de gir`NO#`m55`NRz`#n%`8.*`EH*`0W5`&aP`%U$`*i4`nJ?`<).`;o8`;dI(`u=)`'=,`;dl`;VqNomor emote `&/#dipakai`RQ%2`2t#`#A#slot to use`#@*N`&.$86mer`/[#ges`Uy'`#E#`);@`*F+`Dl)`*F+`:5*`2k*`-l*`aW5`Lz,`#S1`V^-3`&N+`%E(`?4$ongkok`;+(`Iv&`&l#","Crouch`If%`#8&Agacharse`Lt$el`&L$`?#,`d#6`qG5`7&6`I3N`;-+`$.)`'*8`14&tik username, lalu `I''Copy Avat`OX#Type a`#P)then`1I$o`#O.Escribe el usuario y a`I6$`#M,`%%)`945`*7*`#G'`w%.`X'M5`#;)`B$'`1**`)w<`+[)`1vA`eR7`Kh8`&H*`(##Hanya terlih`hN$lay`6<$u","Only visible to you","Solo `1h%86 lo ves`MJ7`*D'`5>-`=c6`sh+`#n*`#/*`?:5`Ex+7`;C%alin Info Model","`&+#model info`#5$iar`#1#`IT#`#@#`-U,`$6*`n1+`0_5`)=*`(I*`0x'`7D9`8C+`EG2`Fa-`9i6`$m,`&4$Buka inventory dulu`-u%tekan ini","Open`#I)first`-o&a`A[#br`-Y#`#G$`-^%`fU#aqu`8.%3`SdQ`&Y4`Ig6`#z35\13`jS5`8,+`.A63`-ZV`<7.`26&osmetik`*8#`#.#cs`#/%`BQ%9tico`,l)`VTB`4t-`%S*`=j3`K15Skrip luar, isi`/6#idak `>%%cek","External script, contents unchecked","S`#@# e`#P#o, sin verific`3k-`Q.*`JT3`J<.`%r2`4+-6`&V*`;f2`h2.`-u+`Aa)`y^6`(e*`)e+`(%5`Is+`+$*`%a*`6**`/55`:6*`%R'`HG.`=>6`@l7`@k%`9m&agar nilai di`bm#h`@w'`bt%T`9l%to apply`c%#values below`bx(`r_#usar los valores de abaj`c'R`#S5`9xJ`9Q;`*b1`Ag9`&q,`#G4`(c*`/d+`#z5`M$0`Ut$(`gM) 15`zh$Walk`Lt&default`#?'`Lv(al`Uj%r (`#A&`-I5`Lsq`UpG`I=*`L0D`%e%`L5$inggi`oD&`&O&3`o5'height`&H(`#=#Altur`o+*`#9#`&=U`c$E`a8^`&IQ3`&F%Batas`&E.1`&E'cap`)j))","L`:=&mi`k+$`&I%`#@#`%V)`+B*`6^2`>S9`#G+`*&2`&Uz`*&:`*#&ampil`-P#di melebar (gepeng)","Stretched view","Vi`^V#stirad`Yx,`Un6`R^+`)s*`:m5`7C*`1i'`>^:`HK*`y8=`Y?(, makin kecil`#/%s`%j$",`#K+l`y;#= more`#F5meno`#F#`_>&s`&G&o`#M%`'uO`&45`bY7`0:*`&45`W#+`$.X`'r8`'3$Cek Lev`HX$hec`#1(Ver ni`#/$`(R4`N%*`V,3`#;.`j'+`p+%evel di Lay`?e#`#4$on screen","Nivel`oa#antall`+D)`B+-`1p*`$z*`yO6`$zD`(')`bB5`:V,`E5&tak l`%G#`aAA`#L$box`aD-Cuad`[0$`'[#`aG'`rW8`:R6`.=2`&4_`b,z`,9)`2%%Cetak Data Player ke Console","Print p`#=$data to c`#B'Imprimi`#>#os en la`#B%`2?,`Wv[`Pue`X6E`(06`(o*`@m3`/F-`Sr+`NG+`#z)`%_*`*:+`R@)F9, `Ep$kalau`+K%`L7$muncul`RD&F9;`fw#if`#H%is missing`RF&F9 si no aparec`RW#`0_-`Z;HF`Ju'`EAB`'+.`(**`FLA`,wW`JiB`QZ-8`G?*`['*`0T%Sorot semua pemain + nama + jarak","Highl`Be#`,e$s`#F$e + distance","Resalta jugadores, nombre y`#J&i`3l-`HJ2`$y/`+ru +`9f)`ebD`#V+`@U3`8v-76`'1*nextbot`'%3`#?%s`&w4`#A'`&n^`$P)`%AZh`fV#`)O%`r@$own (merah)`%P+downed`)Y'only (red)`%V)solo ca`F9&dos (rojo`F2)`)NN`fw_`3,u`s:?`a+:1`8Q'`^R.`=>+`8-&`a/% & skin,`(+%`ka*HP`k[&`a^'`#Q%s,`'x$on your devi`*^#`b$/ y`#T&`(<#`q/#`DZ&79vi`A=,`bEz`#n.`e+6`(a-`A0*`#S*`Rg-`(n4`nMz`#b2`c?6`scA`:B6`oL2Dafta`yl% + ganti slot 1-6","E`#<#list + change`#B#s`#C%L`Mx#de`z<$s + cambiar ranura`#K&`0L5`e'5`QFB`yc8`1i(`;29`)G*`-n7`fh5`;F+`'T7`%v#`'4#Ganti`2$#pla`-($`&I$`=2C`%#P`$D$Restore Semua`3M$`#3#all`#1%aurar to`Od#`)Y5`A#2`cPE`2%*`W2'`dC.`.%*`T;5`Nl*`*c#`Nl'`+2#s`Nm%`*R$`Nn,`kLM`*$8`$P$Mainkan (Baru)","Play (new`7Z$producir (nuev`7K9`<z9`4u)`Bj*`&A3`#d#`5)%Kamera menghadap wajah karakter`*E$era faces`4h$charac`#A$La c`V'&mara mira al personaj`N1E`Ic5`(f6`_M*`2t7`Jn6`3s2`Vm:`_M*`b'5`OT6`5r*`3s,`'N$Jarak k`'2$dari`'O%(stu`>%#`'M%`@m& from`'[#","D`@d& de`'U-a`Nk#ar`a,-`@AC`((g`.[6`R)+`'M*`6;)`'hD`sh%aik/turun`&n%","Move c`&a$up/down","Sube/baj`&@$`&S*`-B@`8qE`1l*`&d[`KpC/`$z4`dz&Geser kiri (-) atau kanan (+`gk#hift left`#C#or r`o%$`#A#Izquierda`#@$ derecha`#A%`&Ss`S8'`-O962`$[#`)N4`=t3`'3.`W_*`$3+`%Q#`9L%ris tepi jendela berputar (lebih berat`&j#pinning window border (heavi`_q$Borde giratorio (`h[)pesad`4q*`D*9`,FP`#/(`D66`kZ,`'&5`mg5`vb,`DD8`)O4`C,^`pM&ransparansi",`#2'ency`#2,`P3*`zJQ`'e*`?:+`%&5`H9*`9e+0`4v%`*'%`rZ#`)z$tembus panda`[>#Makes the`*+&see-through`=;#ntana`oU*t`%l'`gW-`)Sz`&Ca`Z[Nembunyikan Gambar Background`T(#de b`#5' image","Ocultar`#3$n de fon`C@.`%p6`1+56`-z*`C@*`#/5`+S+`[:5`-G+`-b*`D'+`&0$Hilangkan g`&.$tem`F2$move theme`&%'Quit`7w#`&&'l`#S&`-r4`%r*`,;+`%rB`G6*`z7A`#/*29`%W$Ukuran Tombol UI","UI button size","Tam`Y<&7o`%L#bot`T/&n`#X$`*84`'C+`+v*`h46`1v&`Jq.1 UI`%*+t`%*$buka UI (`zc()`j8%-`%A,`#F.`%N=de abrir`#Z.`%dz`23/`kYE`%y&`#P4`X-3`#k#`4W1`)+5`1n(`4n0`)3@`5*z`2F1`5*+`*2WSayap Kiri Kana`CS#id`5G#gs","Alas lateral`Of#`$85`$^)`'V*`?UD`*84`&i,`(<%ampilkan s`%2#di samping menu`BV#ow`%7$ besid`12#`#@&Muest`N$#as junto al men`(M$8`YQ)`aO-`'2*`e),`&5M`MqA`c)+`su5`-V*8`4;%`/U%seluruh`%p# d`&O&`(S#ze of`#<$and`(b'`/F.`&6* y`&R#`/5X`%>G`'H4`P(6`'<8`VQ&t`:R#`u;$fitur`&1#tutup`.5$Turn everything off`&;#close`#F$Apaga`Zw# y cierr`7s#`.w-`1/8`#G)`Cv5`%h*5`12*`2F5`;t6`/[*4`*5)`&sO`3E.`-J%`2V$Auto Crouch","`#1)`2k%`Hv#`2I)`#S,`1#O`#e*`$U/Jump`$S&Jump`$Q:`#O%`$OT`#c#`$M*Infinite Slide","`#4,`$W5`#Y/`$^O`#h-`$d*Lag Swit`'7#`#0(`$Y5`#Q+`$UO`#d)`)A0arry`)@'arry`)?;`#Q%`)>U`#d#`$Q/`nc$Das`*v'`#5(`$[:`#[+`$cT`#i)`93$ky Abu-Abu Pol`hI#Plain Grey Sky","Cielo gris lis`Gr,`h<+`XnA`/l'`d):`JL*`?[6`<4*`hf6`d55`K3&Langit abu-abu polos tanpa awan`3d#matahari`&<'grey sky, no clouds or sun`&N,sin nubes ni so`z',`&Zr`&B;`st)`A.+`qY6`52*`'N5`#G*3`*D)`4KB`6I*`o@+`#S*`:55`7$+`52*`$F*`Q,)4`TX%Link`Pq&`+P$Sky`MH$ link","Enlace d`Ms%`Mb$ciel`+o,`az+`$P)`%7*`h$*`7m'`Y&.`?r5`)@k`?K%RL`P_&jpg/png`eI$ID Roblox","`#<&`&4$URL or`#A% ID",`#k#`#H&o ID de`#d(URL`Ix)`%_8`#h'`$v)`dTC`$Y)`%L#Pasang`(I,Appl`-l#`S0'Aplic`V2(a`(G/`I)-3`,u)`/d+`(/>`MO65`(#-`W1*`(bpPakai`(d&`r5#link sebagai l`1i#","Us`HH$linke`Ya% a`_P$s`&o#Us`Vh.e`,>$como`&iy`quB`-LZ`'tz`'tHSuasana sore `6%%Eve`l)#mood","Ambient`0U#atardecer`5c,`Es)`'$*`#/+`vi*`&p5`8[+`Os5`SF6`5/+`dF*`&p+`%q,pantai","Beach`%l2play`j;,`%hz`+(.`Rx9`0t*`Mo,`%Y%hader 4K Ring`U%#L`u2#4K `#?$`S##`#H&liger`,h,`Jl+`:M5`8Z*`K,8 4K`:k)`L;+`pN*`:,*`,9*`rL*`%W%Realistis dengan`(A#ulan l`(J&`#F&c with floor reflections`#F(a con`#>$jos en el su`93.`A(*`<:+`<y*`/y*`/.5`g'*`[8+`.G5`+_6`<m+`C&5`O0+`/aA`09+`uA+`%94`l(8`5&%erforma Tambah`*W#More p`#<%nce`'X#ndimiento extr`-@-`am2`%V-`Et+`WA*`Vi*`k@*`(G*`l'>`*d.`&%*`Zv*`g.A`f>,`#S*`&U$Batas FPS","FPS lim`8H#L`KK%3mi`0k$`#F$`*V47`$3)`0B+`'t)48`#i#`$C#Dip`:%#saat FPS Stabi`ak#yala`9u$d while`#?#l`$N# is `M@#Se us`,o$FPS es`#F#`9dL`FI9`*5+`XL2`k>HFPS`0^*`,^55`Ln2`3S-6`+_%`&S(","`&@(`(9%`&/(`$HsKunci`%K#di `ud# b`)f#agar tidak naik tur`M3#Lock`#S#to`?A%mit for steadier fram`j9#Fija lo`*[# al l`*P*`HO4`9>-`u,,`'I-`li+`0m5`MA*`2k+`M5536`&<&rangi Efek Gerak`04#duce moving effect`5,$ducir efect`TA#`%S1`fx9`2h+`??)`*c+`-c5`/3'`A=9`PG+`+S*`,:>`43*`Q:-`Ib+7`h+,partikel, jejak, asap,`TM#api`h1&off`#M$cles, trails, smoke, fire","Quita`#J#`)d&culas, este`#,#humo y fueg`XD-`hMA`766`hY*`4X632`-_>`7O/`MK)`v=7`#T3`'L-5`lH%Grafik Rata`u%$`@*.max graphics","Gr`&m$61ficos`re#`#5&ximo`@D%`+=,`I'+`U@6`6i5`sS6`JV*`.o+`#G*`'S)`,c+`A(d`&_%maksimum`^K%bayangan,`2,%60`3Y%M`&n)`A7#out shadows,`#J% c`sx#M`&w+sin sombra`#K'`A<7`&8P`^.t`A=,`++*`;FP`%l%`zy-`6@#an Ping`zp&`5I#nd p`#7$Mostrar`#:#y`#8&`)&4`zU8`:'.`rpY3`yv%Pantau`%;'ping`8d#tas layar","Watch`%J+ at`8T#top","Ve`%Q* arrib`C-,`%@*8`%@o`,z4`j66`FL8`MO%tatistik Player Eva`r>#`#+#`P%#er sta`8O#Estad`4C&sticas de jugador`;[#`(Q4`=P+`eK5`F2+`&/)`-%'`AS:`#G*`&n*`l+&ompat lebih tingg`Ck%kena`(@#gir`cV$celah","`wK#higher`7i#edges`)6#gaps","Salta`3O(`3_#tocar bord`&1-`3T7`%&&5\13`,.5`7o+`0?>`Dp_`$R6`)p*`#G*`9R+4`?O%ekuatan Edge Tri`zx#`#0( pow`TT#Fuerza de`#M,`,P5`[c+`#U*`I@$oro`S4#t`N=% k`[-#`+2#xtra upward boost","Impuls`NC% hacia`.F/`$Q;`'g1`'(-`#G*`&Y*8`Zv*`;W+`(?4`NDD`@B%em`V6# otomatis setiap mendarat`yJ#unce on every land`3w$Rebota al aterriz`28#`$g4`0Q6`F'7`0Q)`'%*`7y+`,A*`.k)`$.C`8_6`9l5`UHJT`/Z$`&_$`&i(height","Altura`ir#rebo`JJ-`AU7`.%5`.dN`'Y8`Rb,Auto`%=%`8'#tombol`%O(`Rh#by`#K+and`8$#butt`Ro#Para`#E+y el bo`Fd&9n`ldO`<V654`$7+`-i5`8oB`B/)`,[2T`&--`$?%`%p'B`%W)`#I(`$:N`#_&`$A*mel`C4#: ketuk untuk l`7.$`7($","Floating`$c%: tap to j`7#&`$u.flotante para saltar alt`K99`%07`':5`ju+`'n5`:b*`7l*`1Z7`OTA`8wz`,[-FPS`Vm#:`H3/efek`P<$stiker m`Gh$or`Y'#: no`H3(`T@%, decals`H8*`W3#:`H:* ni`Tb0`56S`$)$`(h5`&B2`i8B`-KB`VKz`_G)mooth (Buka `ec#)","`#9%FPS (unlock)`_O%suave (sin`[I,`#C&`%K4`*^653 (`''4`Y^3`^OG)`Em%ampai 24`Np$kalau`Hv$ HP`:E#uku`:,#U`/*#`#L&if your screen allows","Hasta`#I'si tu`w)$lla pue`Ft#`,<B`#G5`OT,`$6&`&E)`W(5`Wh+`.j5`.[+`?S5`;_3`Bh)`3;%`Ip'`g+$ts`4[5de`g9#`Im-`2a[`J8P`5K5buka daftar pemain`5D2open`L>&li`Cq#Abre la`#2#`EH#`L71`kxG`'J5`#;*`g>*`4^M`M*qHidup Kembal`zL$spawn`#-#vivi`Ce8`0^*`2Z6`jM3`XH/`$X*Lagi O`Ew%","`=d#r`$f. auto`N6'tic`:8)`$xz`'c4`YE+`3g)`98*`MN*`+x+`#b2`+_)Langsung`&%&`Qs$do`&/%`#7$as soo`#+#you are`#E(aparece al ca`N/#`&Iz`*20`%e5`WQ+`a:A`R*K`+p.`$F)`CO&`+j% ke Te`Aw#D`&S&turn to where`&u#fell","Volver donde ca`2%(`5F,`;(7`3K+`/$)`.I*`hC2`LHN`%o5Pindah ke posisi tadi setelah`-/)Teleport back after`-M+gresa tras r`*,&`*%)`LD:`(3)`sT'`2r-`&eN`*U+`#S5`MC6`+o8`0b/Sekara`S1%`-D$now`0a*hor`VH-`-,z`/S0`ss6`t'+`#n*`v[%P`P$#`as$arakter sedang`/i&Use whil`,0$`0*)`,%$54salo cuando es`;P%69s`,H)d`3o,`OwB`%VB`+o>Fly`HZ#Noclip`;1#y`R2#`#4+y`#2(`*24`fU+`Z^*`Q<B`(N*`WM58`?[%Arahkan kamera`K1#/turun lalu jal`w-#Aim`TI#c`#J$up/down`%Q#move","Apunta la c`8G&mara y camin`ll,`*:*`3w6`%f3`C-.`BR2`&J6`(+.`=85`n[+`'U+`4C&cep`f'#Fly`(I%speed`og#locidad de vuel`R_,`ZMK`6c.`6T*`E>*`0x5`%42Seberapa `%;# terb`00$How fast`6M$`%P#Qu`-&& tan r`(O&pido`%T#`ET.`+8B`%IJ`(A-`&c'`0f*`y.-`*'*`bV'embus di`f+# (hati-hati jatuh)`u<#lk through walls (do not fall)","Atraviesa paredes (cuidado)`&*,`-LC`+c4`z6'`%v-`T4*35`Ol*`WC3`*,.`g-5`1l*`Ol'Hapus Invisible Wall Langit`6J#move sky i`#F'`&T#`)U#itar muros`#B(s`f[#ci`,0.`&4*`)b*`&4P`.h5`@$5`Pa+`)S+`$a4`#;+`E<*`.:+`&d&nya`*9'transparan yang`bk%, bisa di-OFF","Only`b_#`#S'ent`'#$, can be undone","Solo`'0%altos, rever`'8#`;07`kp+`Y3*`#/*`&R)`'QW`<#.`/+*`AyA`b+>`Z-# `n(%`*f'Sky`n%% lim`#6#`n+%`L)%73nim`6Q,`n.r`xd.`qY5`)t*`L5+`&**9`nR&`)n$di`wj# ke`)h$an ini`)z$dibuka`1=$ls above this`&6&are`TQ#`6r#Se abren`)i%sobr`W/$ a`&U#`TM[`)ZZ`cx+`-g5`KX'`.K.`(Et`CA>Masih Lag? Paksa Lanc`xx#Still lagging? Force s`e4#`C>$4\191A`*l$86n hay la`#N$zar fluidez`2R,`7b*`H96`AB5`8F+`nP+`&+1`*Z#?`bV*`Iy*`5r5`$0+`<c2`H=6`?g.`goC`=G&mua penghemat sekaligus, kunci 6`dy#`/2#l savers at once,`#@% lock","Todos los`K&#ros, fijo`#i(`,:X`H'+`BP2`Hf.`:A5`('*`Ue3`&r-`7e6`,.*48`l?2`k>;`&7&`,*$ode H`'M#Baterai","Battery`'A$","A`&y# de bate`Aq%73`0<,`2d+`%'7`'I4`>+6`#n+`*t5`rD+`1#*`V@*`qQ5`MX6`$a*`7i,`&Z$Nyalaka`_-%`&9#ai lemah: 3`'.#, grafik ring`KU#For low b`'-$`#L(l`4e#graphics`'O$`'5) baja`$%*`FE&ficos liger`va.`&,>`78;`$:&`**)`zO7`uJ5`,t*`#b'`-L.`0k*`?Q%Matikan L`rv#3D (AFK)","Turn off 3D view`#<'Apagar v`l[#`#T)`.bL6`+8*`zG+`#z(`V&%ling `1-%aat AFK, dunia game tidak digamb`5y#Best savings`V@%`#W#world`Hy#dr`^S$M`(T&ximo`1E% al`:_#r AFK`%Q7`,jf`ua;`,[@53 AFK`)Z&`LW-`Zi6`:o6`$?*`vh62`?:%`1A#Nokia Burik (HP Kentang)","Potato mode (very low-end)","Modo patat`1L^`iF3`&F.`'-*`#G5`'Q'`7(9`-b*`BX>G`0X$kotak polos, tanpa efek, animasi orang lain mati`VC#a`0k(, no effects or others\226`$x#153`#p$tions","G`1#-planos, sin efect`1/*`03x`4D3`9_.4`+,N`oTA`(q+`2&6`R>+`(J44`sU%Angka tampil`6I#ja,`3w#asli`0C%berubah","Display only, real`#O#unchang`Gu$olo visual`(S#cambia`>m#`>Y/`.m*`2i5`G46`AE+`Y+*4`63-`'0+`(0*`$?)`O&+`(#>`,f9`C$+`(b6`)G*`C0%`'T$Fake`&H%`#.& numb`>T#N`G@&me`>[$FPS fals`Vj,`B(?`+C.`O&+`&b-`%T6`=P+`jd%`%<$`NO%`)w$k`<t#N`%;# sh`m,$`%A,mostra`lm*`%=b`%8)`T/>`*SG`%^%mbil stars/tiket`k8$k`yD(t`yD$awal`1%#ab`#R'ckets, then r`y_1were","Cog`QN#rellas y`f(#`kx#`%x4`0u*`O'+`965`P&+`f(5`kF?`wJQ`'[C`lEA`*?&Nama Lagu`0D#ng name","Nombre de`oJ#anci`Cr%9`tV#`(N(`$.*`N'5`+e'`.q.`*L6`)M%Judul by penyanyi, atau link Spotify","Title by artist, or a`#C&`#P#","C`%<+`#Q(a, o enlac`)A)`N,E`Rp3`%x.`,&+: separuh aku noah`%f$Link MP3`%Y$ID Roblox","MP3`%l$or`#8% ID","E`%,#`#W#o ID de`#W(`'%4`4&3`+x-40`#x#`%8)`9k*`YX7`$k)`EZ$utar / Stop","Play`#1(Reproducir / Par`EY#`0f=`U%/ /`$v6`WL*`.8+`UX%alin `'?#Liri`)@#opy lyrics`)S'opiar`)=%`,+#et`aA*`Wn9`BH+`Rk7`'uZ`,v5`'p2`yU6`-ZMVolume Mus`&U#Music v`#8#",`#A%`/>,`It6`2n+`[M5`@(+`Ej*`(d5`$w&Loop`1H&`#/#so`xX#Repeti`*6)`y^.`&:U`)s)`0b(`)u#`0N.`)v.`#R(`#-&`JT$ulai dari Men`lW$tart at (min:sec)","Empez`#w#`#:&`Jv#`,m5`@-2`Da9`658`wJ*`*>*`G.+`#d+:`'@4`+e*`#oD`Rd%Contoh 2:30. `t>$untu`2f5E.g.`#O%`2O#`2l)`EQ#","Ej`#E&`EG#`2y&`st8`c$553`#m#`I,)`tRP`3MT`3F&Durasi Potongan (detik)","Clip length (seconds)",`#U#`8=*(segundo`#@#`%6)`n0M`UK+`>Q+`)h*`)4f0 = sampai habis. Isi ulang ID setelah di`KP%0 = to the end. Re-enter ID after `KY$s`#O%hasta el fin`Bd#0 =`JA5`%1*`#;+4`:d)Playlist`8=%list`/J&`:O%de p`#H(`0Q4`5N[`1P5`=?*`#b'`$F9`Fi+`P?1Lagu Berikutnya","Next`3g&Siguient`Ej8`3N8`#G)`zD2`iP-`+8*5`5P&agu Sebelum`$m$Previous`$q&Anterio`<q8`$pB`H++`D;2`+l.`xy2`:@.`=F%Kabur`5R$Nextbot","Escape n`#4$s","Huir d`#6+`$>=`-/#`#z'`Ea$arak Baha`&P#Danger distan`De#D`#.$ia`+9#eligr`Nf,`;76`/Q+`&F5`;O+`#;)`F#*`Zn662`:(&t`2E$Warna",`#4%tion`#0'`Ig7`2&M`P-7`+(*`/S*`AO*`=p+`(g%ecerahan G`Kv$Brightnes`om#rill`'<,`%*Z`OO*`II8`$j&kuatan Motion Blur`g8#`#1#blur str`6J#","Fuerza del desenfoqu`KK,`%1K`QE.`&x+`$c+`&l'p`%&#Surf","Surf spe`_I#Velocidad de s`#D$`$iY`?R2`T2-67`$W$`$n#Tandai`A@# Bou`-%$Mark b`#1# sp`.7$Marcar puntos de rebo`2o*`8Q-7`de5`%K+`Gg6`-c5`+*+`lV5`-T,`#b)`#z)`pH3`UC6`2--`*R&`&_%tepi tinggi de`>(#warna mer`:y#`&s#high ledges in r`(w#`&y# bordes altos en roj`-$,`'$z`'$e`0*5`yL+`0**`7-5`KC3`-8-`aW2Pilih Map","Choose m`#0#Elegir map`sE,`cR6`rR6`nv+`.s*`7>*`8A%Belum tersedi`<K#ot available yet","A`es&n no disponibl`,q,`xs6`jrK`;T.`Qu>`_z)ID Model`')%Map`wX#l`Hy$`Y$#l`#5$o`#3$`$))`at+`-,=`WC-`'0>ID`$U%publik`<X$Creator Sto`f_#Public`#:,`%7-p`'S&blic`lm#`#k.`%Lg`+T-`H++`I,6`<;*`'x*6`R,%alam bernuansa biru dingin`Ru#ld blue night`*S#che azul f`xX%73`Z*,`h<7`-A+`0>4`,_*`Af+`mO5`>s*`B>7`1d6`G<5`rg&Matahari sore keemas`pK#Golden evening sun","Atardecer do`pK,`0I9`5U6`fd+`GS*`0(*`Z+5`4_+`3m+`Gb&ngit ungu pink d`yv#lju tur`%E#Purple sky with snow","Cielo m`%X# con nie`ol*4\15`GU*`<5A`X@+`0n5`)x7`6T*`Q-*`-02`+q)Awan gelap, hujan,`&'#tetesan a`_<#Dark clouds, rain and drops`vO#bes, lluvia y gota`Hl)`(H.`$S)3`rj69`xI*`GU+`Wh*`&/M`4y*`$<*`,Q8`&G$Efek Kaca","Glass effec`Ku#fecto crist`T##`%p4`:=+`-R5`#;'`/^-`Qb,`#G4`Kc6`)y*2`%G%Sembunyikan Semua Tombol","Hide all buttons","Ocultar todos los boton`W%#`$6)`PAM5`0?*`hV)`dDB`:2'`Aj/`(s5`#/)`nf'peed Pad Booster`g;#eed pad b`#7'Potenciado`QH#pad`.^,`+:)`?S*`Vx8`+845`yv)`ZX3`HU:`(l*`LE'`JC&`%X(`#-%`JI0`JAz`#n2`&VP`(+%tretch Lay`u:#Screen`Nd#tch`VT#tirar pantall`9Y,`tw+`;.*`-w*`X,C`-,47`8N%`)k%er Det`r4#`#5(`g*$`Nq+por `g%%`'Tz`#n2`'0*`.*6`gQ^`&3*Maksimum`Cp#x`Qy1m`>h$61xim`xr8`&-u`JoO`7.+`Ht%onus Geser`*q(wipe bonu`XR#ono a`VP#liz`#D#`$l)`'+*`$-)`'7+`%,5`2q*`e^3`*z5`4q$ Kl`^Y#Clone`4s)B`4a$ de c`#E$`$@4`46?`%W-`(G+`@H+`$g$Hapus`6i%`$l%Delet`6i$cl`6I%Borrar`#3(`$#5`$n*`$SC`+F4`6AeGambar Tema (lin`sJ#Theme image`#8(Imagen`M0#te`,2-`TV+`%3*`#/*`1h*`$g+`@q%tur`:q% Jump","Adjust jump`))%","Ajustar bot`u*(de salt`Vu-`-+*`gk6`+R*`;$M`=i?`(Z-`H),`%r$Ukuran`%t* (%)","`#.#`%q$ size`#:%Tama`%s%7o`#7%`(w)`25A`B5+`%nC`$5#`)S$`/t#`$l#Kiri/Kan`KB#Move`'y$left/`he#`#:%r izquierda/derech`WxM`@8E`@k+`3e62/`&P4`4>,`%h/Atas/Baw`ad$`%h'up/dow`&$&r arriba/aba`aS*`%_m`4p*`NT*`Hb+`%_)`tb,`34+Hilangkan UI`E7&UI`-8(B`-0*o`EB%`#N#`,WX`EfD UI`%#+melayang ON/OFF s`3Y#t`GG&Floati`#B(for`GV-`%D+flotante`#R%`%I[`La+`<y*`'n)`Jy+`UP548`(.)`#H8`&:+Rekam`BK.record`(?5de grab`:g*`IvR`gp*`wd5`?G+`4x)`2Y*`;'2`%M$lewat Roblox, simpan ke galeri","R`%b$via`#I(ave to gallery","Graba`V/#`#G$`JL7`%>Z`JL6`BU+3`$P&)
local asli=setmetatable({},{__mode="k"}`#L&func`u9#pakai(o) if not (o:IsA("TextLabel") or `#9)B`)($)) th`)>#turn end `$)$k=asli[o]`#[#.Text`#=%v=T[k]`$8&v`#f5s=`#X%if s~=v.id`WV#`#/#e`We$`#/$s`#/(th`#t/`$T%=k`$S%=v[gz] end`&(.ganti(kode) gz=kode`.k#_,o in ipairs(Z:GetDescendants()) do`&h(end`#YHif`&z+ox"`&v%`#h$l in `#g$gy`#T'.Placeholder`%K#=l.Searc`%y%`#D0gy[gz]`#H&break`$y#`#'*for cg,v`$A(kt`$A#v.lbl`&b$`#n$[cg`(O#cg`#^#if pS`$H$pQ`#K+pS`#K#pS`#K&writefile`#R%call(`#8',"nocturne_lang.txt",`'a$`$v%
R(bh,"Bahasa / Language")
`&U$`%7#`'B%{{"id","Indonesia"},{"en","English`#4$s`Pu#p`=y(l`#;#th`I/,`-u)`.5*62"}}`&L#d9(bh,v[2],`*#&()`*%%v[1]`%?#`#(#
m.lang=Z.`)7(Added:Connect(`#g'o) task.defer(`*5#,`*5$)
`#<)`$?)`+P$ok,k=`'/$`#?)`,=%readfile(`'@1`$w%`%0$ok`-,#gy[k]`#-#k or "id`#J%
end 
ku("Farm")as(95,"Menyelesaikan..."
)do`$j%em,lh,cy,en cd.InputBegan`%x0aZ)if aZ.User`#L#Type==Enum`#7,.Mouse`0g$1 or`#XDTou`,Y&if em`/e/`%%)=true,aZ.Position,s`#.(aZ aZ.Chang`(>2`%?.Stat`$c/`#8#.En`1e$en==aZ`$b$em=false en=nil`,2&)`#+&m.winDrag=bS`&w$`$X7li)`%f$and b.same`#T#(en,li)`$=#`'y$lj=li`%['-lh `%l(=UDim2 .new(cy.X.Scale,`#.#Offset+lj.X,cy.Y`#?(Y`#?)Y`%6'`4q(eo`%c%pP`(I+Click`'$1eo=not eo ce.Visible`#5&s.Size=eo`%e#`%(%from`$Q$(cc,38)or`#>4gA)end)pO`$V9gS)m.hot`'C'`+?5g3,rS)if rS or`7s#b.hotkeys`*@/if g3 .KeyCod`)G&`#1%.RightShift`#[$gS()else`#X;J`#O%P(not
gN`#U@K`#U$`0.#spawn(b.lagSwitch`(1'd.finish`'b)`#U)animate,true`&r#end pF()`9F-uE()b6`(t%bj
,bY,dA,f3,fs`#9$,`#)5 g.XianoStrafeOn`#j&.reviv`#4(`#J3
b.crouch`#[)ticket`#E'`2e$b.`fE%Set`$F$)`#='larpOff`#4&i.setGroundAcc,nil)`$J%CfgTok`.8%i.o`$B&`3s.if b.afkOn`'Q$`#0#Farm(`$H$`'J&`$O&espClear`#4'antiAfk`$z%`%;'ky`W7#`#:-l`z8#Off`#L(hader`#5*perf`#3*musik`#4*anti`#i+u`#T,spo`$1,`'V$`#5)tema`#3*jum`'%#`#3&chea`#i+rekam`#4*kac`#h+gera`$v+main`#3*nag`#T)i9`&=+iK`#2+fq`#2,r`#P,F`#2,J`#P,`(T*`)1%AddonCleanup`-n%`#<0(`(h-`#o(`,h$nn=g.UnlockAllStop`E$#`)^%nn`#f8b.snd:Stop`#/&Destroy`#V#)for uF,uG`A0(m)do`+%/uG:Disc`1k%`#a#m[uF]`6u'`#T.Z`$6,end`%t&`%o%=uE end`>g(uH)`2@%debug.traceback(tostring(uH)`#t#`Gy%nq`B,*`&X/o=(getgenv`=S$`#/$())or _G`Hi$`$d$LoadingGui`&x%`#;/`%G+`'8#warn("[N`?%%|`#T#] error: "..`%/'
ii)`(R6p`$u@p`1M%howErr`$r%`#8,("Error saat menjalankan script",ii`)F7game:GetService("StarterGui"):SetCore("SendNotification",{Title="`&&,",`G=#`$b$, cek console (F9)",Dur`#g#=6}`)?&
]====]`Kz.lapor(teks)
`'=%cek] " .. `#:$if setclipboard`)4*`#;*,`#R$`Ed#`&$.
`&%W `&&$ = "Cek S`';% `OI#=`$A#, `%k& = 60}`Do#`#(#`%i&, err = load`)U%src`%S#not f`%L#
`&/%`)z&err))
`,T$`#s)ok, e =`,6&`#k'ok`&=$`#l.)`&6$]=====]
local A = "#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[^_abcdefghijklmnopqrstuvwxyz"
local idx = {}
for k = 1, #A do idx[A:byte(k)] = k - 1 end
local out, n, i = {}, 0, 1
while i <= #data do
local c = data:byte(i)
if c ~= 96 then
n = n + 1 out[n] = string.char(c) i = i + 1
elseif data:byte(i + 1) == 96 then
n = n + 1 out[n] = "`" i = i + 2
else
local off = idx[data:byte(i + 1)] * 85 + idx[data:byte(i + 2)]
for _ = 1, idx[data:byte(i + 3)] + 5 do
n = n + 1 out[n] = out[n - off]
end
i = i + 4
end
end
local f, err = loadstring(table.concat(out))
if f then f() else
warn(err)
pcall(function() game:GetService("StarterGui"):SetCore("SendNotification", {Title = "Cek Script", Text = tostring(err), Duration = 30}) end)
end
end

local function jalankan()
    g.XianoKeyOK = true
    local ok, err = pcall(isiScript)
    if not ok then kabari("Gagal: " .. tostring(err)) end
end

local gui = Instance.new("ScreenGui")
gui.Name = "NocturneLoader"
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.ResetOnSpawn = false
gui.DisplayOrder = 999999
gui.Parent = (gethui and gethui()) or game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")

local box = Instance.new("Frame")
box.AnchorPoint = Vector2.new(0.5, 0.5)
box.Position = UDim2.fromScale(0.5, 0.5)
box.Size = UDim2.fromOffset(280, 140)
box.BackgroundColor3 = Color3.fromRGB(12, 12, 12)
box.Parent = gui

box.Size = UDim2.fromOffset(440, 180)
box.BorderSizePixel = 0
Instance.new("UICorner", box).CornerRadius = UDim.new(0, 14)
local cahaya = {}
for i, tebal in ipairs({2, 6, 12, 20}) do
    local st = Instance.new("UIStroke")
    st.Color = Color3.new(1, 1, 1)
    st.Thickness = tebal
    local lapis = Instance.new("Frame")
    lapis.Size = UDim2.fromScale(1, 1)
    lapis.BackgroundTransparency = 1
    lapis.Parent = box
    Instance.new("UICorner", lapis).CornerRadius = UDim.new(0, 14)
    st.Parent = lapis
    cahaya[i] = st
end
local skala = Instance.new("UIScale", box)
skala.Scale = 0.2
game:GetService("TweenService"):Create(skala, TweenInfo.new(0.5, Enum.EasingStyle.Back), {Scale = 1}):Play()

local foto = Instance.new("ImageLabel")
foto.Size = UDim2.fromScale(1, 1)
foto.ZIndex = 0
foto.BackgroundColor3 = Color3.fromRGB(25, 20, 40)
foto.ScaleType = Enum.ScaleType.Crop
foto.Parent = box
Instance.new("UICorner", foto).CornerRadius = UDim.new(0, 14)

local bawah = Instance.new("Frame")
bawah.AnchorPoint = Vector2.new(0.5, 1)
bawah.Position = UDim2.new(0.5, 0, 1, -6)
bawah.Size = UDim2.fromOffset(280, 118)
bawah.BackgroundTransparency = 1
bawah.ZIndex = 3
bawah.Parent = box

task.spawn(function()
    while gui.Parent do
        local denyut = (math.sin(os.clock() * 3) + 1) / 2
        for i, st in ipairs(cahaya) do
            st.Transparency = math.min(0.95, (i - 1) * 0.25 + denyut * 0.2)
        end
        task.wait()
    end
end)
task.spawn(function()
    while gui.Parent do
        local p = Instance.new("Frame")
        local s = math.random(2, 5)
        p.Size = UDim2.fromOffset(s, s)
        p.Position = UDim2.new(math.random(), 0, 1, -6)
        p.BackgroundColor3 = Color3.new(1, 1, 1)
        p.BorderSizePixel = 0
        p.ZIndex = 1
        p.Parent = box
        local t = game:GetService("TweenService"):Create(p, TweenInfo.new(2.5), {Position = UDim2.new(p.Position.X.Scale, 0, 0, 4), BackgroundTransparency = 1})
        t.Completed:Connect(function() p:Destroy() end)
        t:Play()
        task.wait(0.15)
    end
end)

local function putarGif()
local function gifToSheet(d, maxSide)
local yield = (task and task.wait) or function() end
if d:sub(1,3) ~= "GIF" then error("bukan file GIF") end
local function u16(p) local a, c = d:byte(p, p+1) return a + c*256 end
local function be32(n) return string.char(math.floor(n/16777216)%256, math.floor(n/65536)%256, math.floor(n/256)%256, n%256) end
local crcT = {}
for n = 0, 255 do
local c = n
for _ = 1, 8 do
if c%2 == 1 then c = bit32.bxor(3988292384, math.floor(c/2)) else c = math.floor(c/2) end
end
crcT[n] = c
end
local function chunk(kind, data)
local s, c = kind..data, 4294967295
for i = 1, #s do
c = bit32.bxor(crcT[bit32.bxor(c%256, s:byte(i))], math.floor(c/256))
if i % 200000 == 0 then yield() end
end
return be32(#data)..s..be32(4294967295 - c)
end
local function png(w, h, raw)
local z, i = {"\120\1"}, 1
while i <= #raw do
local part = raw:sub(i, i+65534)
i = i + #part
local n = #part
z[#z+1] = string.char(i > #raw and 1 or 0, n%256, math.floor(n/256), (65535-n)%256, math.floor((65535-n)/256))..part
end
local a, c = 1, 0
for k = 1, #raw do
a = (a + raw:byte(k)) % 65521
c = (c + a) % 65521
if k % 200000 == 0 then yield() end
end
z[#z+1] = be32(c*65536 + a)
return "\137PNG\r\n\26\n"..chunk("IHDR", be32(w)..be32(h).."\8\6\0\0\0")..chunk("IDAT", table.concat(z))..chunk("IEND", "")
end
local function palette(p, n)
local t = {}
for i = 0, n-1 do t[i] = d:sub(p+i*3, p+i*3+2).."\255" end
return t
end
local function blocks(p)
local t = {}
while true do
local n = d:byte(p)
if not n or n == 0 then return table.concat(t), p+1 end
t[#t+1] = d:sub(p+1, p+n)
p = p+n+1
end
end
local function lzw(data, min)
local out, count = {}, 0
local pre, suf, first, stack = {}, {}, {}, {}
local clear = 2^min
for i = 0, clear-1 do first[i] = i end
local size, nextc, prev = min+1, clear+2, nil
local buf, bits, p = 0, 0, 1
while true do
while bits < size do
local byte = data:byte(p)
if not byte then return out end
buf = buf + byte * 2^bits
bits = bits + 8
p = p + 1
end
local width = 2^size
local code = math.floor(buf % width)
buf = math.floor(buf / width)
bits = bits - size
if code == clear then
size, nextc, prev = min+1, clear+2, nil
elseif code == clear+1 then
return out
elseif not prev then
count = count + 1
out[count] = code
prev = code
else
local incode, n = code, 0
if code >= nextc then n = 1 stack[1] = first[prev] code = prev end
while code > clear do n = n + 1 stack[n] = suf[code] code = pre[code] end
n = n + 1
stack[n] = code
for i = n, 1, -1 do count = count + 1 out[count] = stack[i] end
if nextc < 4096 then
pre[nextc], suf[nextc], first[nextc] = prev, code, first[prev]
nextc = nextc + 1
if nextc == 2^size and size < 12 then size = size + 1 end
end
prev = incode
end
end
end
local W, H, flags = u16(7), u16(9), d:byte(11)
local p, gct = 14, nil
if flags >= 128 then
local n = 2^(flags%8 + 1)
gct = palette(p, n)
p = p + n*3
end
local scale = math.min(1, maxSide / math.max(W, H))
local tw, th = math.max(1, math.floor(W*scale)), math.max(1, math.floor(H*scale))
local empty = "\0\0\0\0"
local store = {}
local function removeBackground(px)
local stack, n, seen = {}, 0, {}
local function push(i)
if seen[i] then return end
seen[i] = true
local r, gr, bl, al = px[i]:byte(1, 4)
if al == 0 or (r <= 28 and gr <= 28 and bl <= 28) then n = n + 1 stack[n] = i end
end
for x = 1, tw do push(x) push((th-1)*tw + x) end
for y = 0, th-1 do push(y*tw + 1) push(y*tw + tw) end
while n > 0 do
local i = stack[n]
n = n - 1
px[i] = empty
local x = (i-1) % tw
if x > 0 then push(i-1) end
if x < tw-1 then push(i+1) end
if i > tw then push(i-tw) end
if i + tw <= tw*th then push(i+tw) end
end
for i = 1, tw*th do
local r, gr, bl = px[i]:byte(1, 3)
if r <= 6 and gr <= 6 and bl <= 6 then px[i] = empty end
end
end
local canvas = {}
for i = 1, W*H do canvas[i] = empty end
local frames, delay, trans, disposal, total = 0, 0, nil, 0, 0
local minX, minY, maxX, maxY = tw, th, -1, -1
while p <= #d and frames < 40 do
local b = d:byte(p)
if b == 33 then
if d:byte(p+1) == 249 then
local f = d:byte(p+3)
disposal = math.floor(f/4) % 8
delay = u16(p+4)
trans = f%2 == 1 and d:byte(p+6) or nil
end
local _, np = blocks(p+2)
p = np
elseif b == 44 then
local x, y, w, h, f = u16(p+1), u16(p+3), u16(p+5), u16(p+7), d:byte(p+9)
p = p+10
local pal = gct
if f >= 128 then
local n = 2^(f%8 + 1)
pal = palette(p, n)
p = p + n*3
end
local min = d:byte(p)
local data, np = blocks(p+1)
p = np
local idx = lzw(data, min)
local rows = {}
if math.floor(f/64) % 2 == 1 then
for _, pass in ipairs({{0,8},{4,8},{2,4},{1,2}}) do
for r = pass[1], h-1, pass[2] do rows[#rows+1] = r end
end
end
local saved
if disposal == 3 then saved = {} for i = 1, W*H do saved[i] = canvas[i] end end
for i = 1, math.min(#idx, w*h) do
local v = idx[i]
if v ~= trans then
local r = math.floor((i-1)/w)
r = rows[r+1] or r
local cx, cy = x + (i-1)%w, y + r
if cx < W and cy < H then canvas[cy*W + cx + 1] = pal[v] or empty end
end
end
local px = {}
for ty = 0, th-1 do
local sy = math.floor(ty*H/th)
for tx = 0, tw-1 do px[ty*tw + tx + 1] = canvas[sy*W + math.floor(tx*W/tw) + 1] end
end
for ty = 0, th-1 do
for tx = 0, tw-1 do
if px[ty*tw + tx + 1]:byte(4) > 0 then
if tx < minX then minX = tx end
if tx > maxX then maxX = tx end
if ty < minY then minY = ty end
if ty > maxY then maxY = ty end
end
end
end
frames = frames + 1
total = total + (delay > 1 and delay or 10)
store[frames] = px
yield()
if disposal == 2 then
for cy = y, math.min(H, y+h)-1 do
for cx = x, math.min(W, x+w)-1 do canvas[cy*W + cx + 1] = empty end
end
elseif saved then
canvas = saved
end
trans, disposal = nil, 0
else
break
end
end
if frames == 0 then error("GIF tidak punya frame") end
if maxX < 0 then minX, minY, maxX, maxY = 0, 0, tw-1, th-1 end
local cw, ch = maxX-minX+1, maxY-minY+1
local step = math.ceil(frames/24)
local pick = {}
for k = 1, frames, step do pick[#pick+1] = store[k] end
local n = #pick
local cols = math.max(1, math.min(n, math.ceil(math.sqrt(n*ch/cw))))
local rows = math.ceil(n/cols)
local fitScale = math.min(1, 1024/(cols*cw), 1024/(rows*ch))
local fw, fh = math.floor(cw*fitScale), math.floor(ch*fitScale)
local lines = {}
for r = 0, rows-1 do
for y = 0, fh-1 do
local sy = minY + math.floor(y*ch/fh)
local line, len = {"\0"}, 1
for c = 0, cols-1 do
local px = pick[r*cols + c + 1]
for x = 0, fw-1 do
len = len + 1
line[len] = px and px[sy*tw + minX + math.floor(x*cw/fw) + 1] or empty
end
end
lines[#lines+1] = table.concat(line)
end
yield()
end
local sheet = png(cols*fw, rows*fh, table.concat(lines))
return sheet, n, total/frames/100*step, cols, fw, fh
end
    assert(writefile and readfile and isfile and getcustomasset, "executor tidak mendukung file")
    local nama = "nocturne_key_sZMza7ua"
    if not isfile(nama .. ".txt") then
        local data = game:HttpGet("https://cdn.imagetourls.com/uploads/tyImg/sZMza7ua.gif")
        local sheet, n, d, cols, w, h = gifToSheet(data, 260)
        writefile(nama .. ".png", sheet)
        writefile(nama .. ".txt", table.concat({n, d, cols, w, h}, " "))
    end
    local v = {}
    for num in readfile(nama .. ".txt"):gmatch("[%d%.]+") do v[#v + 1] = tonumber(num) end
    local n, d, cols, w, h = v[1], v[2], v[3], v[4], v[5]
    foto.ImageRectSize = Vector2.new(w, h)
    box.Size = UDim2.fromOffset(440, math.clamp(math.floor(440 * h / w), 180, 290))
    foto.Image = getcustomasset(nama .. ".png")
    local k = 0
    while gui.Parent do
        foto.ImageRectOffset = Vector2.new((k % cols) * w, math.floor(k / cols) * h)
        k = (k + 1) % n
        task.wait(math.max(d, 0.03))
    end
end
task.spawn(function()
    local ok, err = pcall(putarGif)
    if not ok then kabari("GIF gagal: " .. tostring(err)) end
end)

local function buat(kelas, teks, x, y, w)
    local o = Instance.new(kelas)
    o.Position = UDim2.fromOffset(x, y - 6)
    o.BackgroundTransparency = 0.35
    Instance.new("UICorner", o).CornerRadius = UDim.new(0, 8)
    o.Size = UDim2.fromOffset(w, 30)
    o.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
    o.TextColor3 = Color3.new(1, 1, 1)
    o.Font = Enum.Font.GothamBold
    o.TextSize = 13
    o.Text = teks
    o.Parent = bawah
    return o
end

local judul = buat("TextLabel", "Masukkan key", 10, 8, 260)
local input = buat("TextBox", "", 10, 46, 260)
input.PlaceholderText = "KEY"
input.ClearTextOnFocus = false
input.ClipsDescendants = true
local masuk = buat("TextButton", "Masuk", 10, 84, 170)
local tutup = buat("TextButton", "Tutup", 186, 84, 84)
tutup.Activated:Connect(function() gui:Destroy() end)

local function panelAdmin(token)
    local header = {Authorization = "Bearer " .. token, Accept = "application/vnd.github+json"}
    local function ambil()
        local r = http({Url = API .. "?t=" .. os.time(), Method = "GET", Headers = header})
        assert(r.StatusCode == 200, "token ditolak (" .. r.StatusCode .. ")")
        return Http:JSONDecode(r.Body)
    end
    local ok, err = pcall(ambil)
    if not ok then judul.Text = "Key admin salah" kabari(tostring(err)) return end
    input:Destroy() masuk:Destroy()
    if writefile then pcall(writefile, "nocturne_token.txt", token) end
    judul.Text = "Kontrol Panel Admin"
    local function atur(nama, isi)
        local ok2, err2 = pcall(function()
            local r = http({Url = API, Method = "PUT", Headers = header, Body = Http:JSONEncode({
                message = "server " .. nama, content = isi, sha = ambil().sha})})
            assert(r.StatusCode == 200, "gagal menyimpan (" .. r.StatusCode .. ")")
        end)
        judul.Text = ok2 and ("Server: " .. nama) or "Gagal"
        if not ok2 then kabari(tostring(err2)) end
    end
    buat("TextButton", "Server ON", 10, 46, 127).Activated:Connect(function() atur("ON", "T04=") end)
    buat("TextButton", "Server OFF", 143, 46, 127).Activated:Connect(function() atur("OFF", "T0ZG") end)
    buat("TextButton", "Jalankan script", 10, 84, 170).Activated:Connect(function() gui:Destroy() jalankan() end)
end

masuk.Activated:Connect(function()
    local key = input.Text:gsub("%s", "")
    if key:lower() == "admin_key" then
        if isfile and isfile("nocturne_token.txt") then
            key = readfile("nocturne_token.txt")
        else
            judul.Text = "Pertama kali: tempel token github_pat_"
            return
        end
    end
    if key:sub(1, 11) == "github_pat_" then
        if not http then judul.Text = "Executor tidak mendukung" return end
        panelAdmin(key)
    elseif key:upper() ~= "XIANOGANTENG" then
        judul.Text = "Key salah"
    elseif not serverOn() then
        judul.Text = "Server mati / sedang update"
    else
        gui:Destroy()
        if g.NocturneEmoteGui then g.NocturneEmoteGui:Destroy() end
        g.NocturneSesi = (g.NocturneSesi or 0) + 1
        local sesi = g.NocturneSesi
        jalankan()
        while g.NocturneSesi == sesi do
            task.wait(60)
            if serverOn() == false and g.NocturneSesi == sesi then
                if g.XianoCleanup then pcall(g.XianoCleanup) end
                if g.UnlockAllStop then pcall(g.UnlockAllStop) end
                kabari("Server dimatikan admin")
                break
            end
        end
    end
end)
