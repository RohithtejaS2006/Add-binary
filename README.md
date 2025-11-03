# Add-binary
class Solution(object):     def addBinary(self,a,b):         i,j,c,r=len(a)-1,len(b)-1,0,[]         while i>=0 or j>=0 or c:             t=c+(i>=0 and int(a[i])or 0)+(j>=0 and int(b[j])or 0)             r.append(str(t%2))             c=t//2;i-=1;j-=1         return''.join(r[::-1])
