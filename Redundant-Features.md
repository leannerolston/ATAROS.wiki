Caret's "findCorrelation" function identifies these features as being redundant (following http://machinelearningmastery.com/feature-selection-with-the-caret-r-package/) 

#Categorical 

|                 | SVN-All | SVN-3I | SVN-6B | WVS-All | WVS-3I | WVS-6B |   
| ------          | ------  | -----  | -----  | ---     | ----   | --     |
| thirdPPron      | Y       | Y      | Y      | Y       | Y      | Y      |
| exclamationmark | Y       | Y      | Y      | Y       | Y      | Y      |
| plurPPron       | Y       | Y      | Y      | Y       | Y      | Y      |
| differ          | Y       | Y      | Y      | Y       | Y      | Y      |
| period          | Y       | Y      | Y      | Y       | Y      | Y      |
| indefArt        | Y       | Y      | Y      | Y       | Y      | Y      |
| secondPPron     |         |        | Y      |         |        | Y      |

# Unigram

Note: 3I or 6B subdivisions failed with "the standard deviation is zero" error 

|            | SVN-All   | WVS-All | 
| -----      | -----     | ------- | 
| absolutely | Y         | Y      |
| add        | Y         | Y      |
| artists    | Y        | Y      |
| arts       | Y        |        | 
| back       | Y        | Y      |
| backpacks  | Y        | Y      |
| bag        |          | Y      | 
| baking     | Y        | Y      |
| bank       | Y        | Y      |
| big        | Y        | Y      |
| book       | Y        | Y      |
| both       | Y        | Y      |
| bottles    | Y        | Y      |
| box        |          | Y      | 
| budget     | Y        | Y      |
| by         | Y        | Y      |
| cable      | Y        | Y      |
| cats       | Y        | Y      |
| certain    | Y        | Y      |
| certificates| Y        | Y     |
| chairs     | Y        | Y      |
| choose     | Y        | Y      |
| close      | Y        |        | 
| column     | Y        |        | 
| come       | Y        | Y      |
| comes      | Y        | Y      |
| community  | Y        | Y      |
| cook       |          | Y      | 
| cookies    | Y        | Y      |
| county     | Y        | Y      |
| cutting    |          | Y      | 
| dairy      | Y        | Y      |
| depends    |          | Y      | 
| ditches    | Y        | Y      |
| donuts     | Y        | Y      |
| dried      | Y        | Y      |
| each       | Y        | Y      |
| easier     | Y        | Y      |
| easy       | Y        | Y      |
| eggs       | Y        | Y      |
| electric   | Y        | Y      |
| everything |          | Y      | 
| factory    | Y        | Y      |
| federal    | Y        | Y      |
| find       | Y        | Y      |
| fine       | Y        | Y      |
| fish       | Y        | Y      |
| fit        | Y        | Y      |
| flag       |          | Y      | 
| fleece.lined| Y        | Y      |
| funding    | Y        | Y      |
| gas        | Y        | Y      |
| good       |          | Y      | 
| guys       | Y        | Y      |
| have       | Y        |        | 
| health     | Y        | Y      |
| hold       | Y        | Y      |
| house      | Y        | Y      |
| housing    | Y        | Y      |
| in.        | Y        | Y      |
| instead    | Y        | Y      |
| it         | Y        | Y      |
| item       |          | Y      | 
| jackets    | Y        | Y      |
| job        | Y        | Y      |
| knives     | Y        | Y      |
| library    | Y        | Y      |
| license    | Y        | Y      |
| licensing  |          | Y      | 
| light      | Y        |        | 
| look       | Y        | Y      |
| loose.leaf | Y        | Y      |
| machines   | Y        | Y      |
| many       | Y        | Y      |
| me         | Y        |        | 
| mm.kay     | Y        | Y      |
| more       | Y        | Y      |
| music      | Y        | Y      |
| must       | Y        | Y      |
| near       | Y        |        | 
| need       | Y        | Y      |
| net        | Y        | Y      |
| nine       | Y        | Y      |
| nothing    | Y        | Y      |
| obviously  | Y        |        | 
| over       | Y        | Y      |
| part       | Y        | Y      |
| pick       | Y        | Y      |
| pothole    | Y        | Y      |
| pouches    | Y        | Y      |
| pound      | Y        | Y      |
| pox        | Y        | Y      |
| produce    | Y        |        | 
| program    | Y        | Y      |
| really     | Y        | Y      |
| regulations| Y        | Y      |
| see        | Y        | Y      |
| seems      | Y        | Y      |
| service    | Y        |        | 
| seven      | Y        | Y      |
| should     | Y        | Y      |
| signs      | Y        | Y      |
| small      | Y        | Y      |
| sorta      | Y        | Y      |
| sound      | Y        | Y      |
| soy        | Y        | Y      |
| space      | Y        | Y      |
| species    | Y        |        | 
| stadium    | Y        | Y      |
| station    | Y        | Y      |
| sticks     | Y        | Y      |
| store      | Y        | Y      |
| stoves     | Y        | Y      |
| stray      | Y        | Y      |
| support    | Y        | Y      |
| ta         | Y        |        | 
| taking     | Y        | Y      |
| talk       | Y        | Y      |
| tattoo     | Y        | Y      |
| them       | Y        | Y      |
| too        | Y        | Y      |
| top        | Y        | Y      |
| tough      | Y        | Y      |
| towing     | Y        |        | 
| toys       | Y        | Y      |
| **trunc**  | Y        | Y      |
| understand | Y        |        | 
| vaccinations|         | Y      | 
| want       | Y        | Y      |
| was        | Y        | Y      |
| washington | Y        | Y      |
| we         | Y        | Y      |
| where      | Y        | Y      |
| with       | Y        | Y      |
