_(Original guide by RetroKoH)_  
Source: See commits  
Original Commit: [20994df](https://github.com/RetroKoH/S1Fixed/commit/20994df5c1b5487a6c01ab6845e6bd027459999b)

On every frame, the game checks to see if Sonic's y-position crosses the bottom screen boundary. If it does, then Sonic dies. As you proceed through the levels, a mechanic referred to as Dynamic Level Events (DLEs) will alter this lower boundary in real time, allowing different parts of the level to have different heights. 

A fairly well-known bug related to this mechanic exists in Sonic 1 where going down the S-Tunnels in Green Hill Zone Act 1 too quickly results in a death once you hit the bottom of the screen. This happens because the DLE sets the bottom boundary to go lower, but said boundary doesn't advance quickly enough.

There are a couple of different solutions to this problem. You can either edit the DLEs to lower the boundary earlier (which is what ReadySonic and Sonic Origins both do), or you can alter the manner in which the bottom boundary kills Sonic. S1Fixed does the latter, but I will show you how to do both.

# Editing DLEs

# Altering Bottom Boundary Behavior

I will work on these parts later.