## General

| *Binding* | *Explanation* |
| ------ | --------- |
| \<ACTOR\>.getName() (*function*) | Get the name of the actor |
| \<ACTOR\>.getId() (*function*) | Get the id of the actor |
| \<ACTOR\>.getHp() (*function*) | Get the HP of the actor |
| \<ACTOR\>.getMp() (*function*) | Get the MP of the actor |
| \<ACTOR\>.getTp() (*function*) | Get the TP of the actor |
| \<ACTOR\>.getLevel() (*function*) | Get the level of the actor |
| \<ACTOR\>.getTargetId() (*function*) | Get the id of the target of the actor |
| \<PLAYER\>.setZone() (*function*) | Set the zone of a player |
| \<PLAYER\>.getClass() (*function*) | Get the current class of a player |
| \<PLAYER\>.getRace() (*function*) | Get the current race of a player |
| \<PLAYER\>.getGender() (*function*) | Get the current gender of a player |
| \<PLAYER\>.isFirstLogin() (*function*) | Check if the current session is the first log in of a player |
| \<PLAYER\>.setFirstLogin( bool mode ) (*function*) | Set the player first login state |
| \<PLAYER\>.gainExp( uin32_t amount ) (*function*) | Give EXP to the player and level up if required  |
| \<PLAYER\>.unlock() (*function*) | Empty out state flags |
| \<PLAYER\>.aetheryteRegister( uint8_t id ) (*function*) | Register a aetheryte for the player |
| \<PLAYER\>.learnAction( uint8_t id ) (*function*) | Learn an action for the player |
| \<PLAYER\>.getHomepoint() (*function*) | Get the player's current homepoint |
| \<PLAYER\>.setHomepoint( uint8_t id ) (*function*) | Set the player's current homepoint |
| \<PLAYER\>.returnToHomepoint() (*function*) | Return to the player's current homepoint |
| \<PLAYER\>.teleport( uint8_t id ) (*function*) | Make the player teleport to the given aetheryte ID |
| \<PLAYER\>.prepareZoning() (*function*) | Prepare the player for zoning |