# Tests

## Suite of contracts on Ropsten

* Oracle - [0xdc6cc91DD9353F583194060FAebCf5904E9b9d62](https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#contracts)
* StakeToken - [0x28811814228F19b0026D3A6B643dC66E5db8a6a4](https://ropsten.etherscan.io/address/0x28811814228F19b0026D3A6B643dC66E5db8a6a4#contracts)
* NaiveTotalResolutionEngine - [0xA80D3709A2DfeABb0Ff30B41Fad857630aD61E85](https://ropsten.etherscan.io/address/0xA80D3709A2DfeABb0Ff30B41Fad857630aD61E85#contracts)
  * BountyFund - [0xe8D38261F0124fe81DaE741B0CB920E4BF389EaB](https://ropsten.etherscan.io/address/0xe8D38261F0124fe81DaE741B0CB920E4BF389EaB#contracts)
  * FractionalBalanceAllocator - [0x5d2B4C3224969a003093c5373947Ef93bC59c9a4](https://ropsten.etherscan.io/address/0x5d2B4C3224969a003093c5373947Ef93bC59c9a4#contracts)
* AlphaBetaGammaResolutionEngine - [0x9eE4a10514Fb6441c40dae0E9219dab95e061373]( https://ropsten.etherscan.io/address/0x9eE4a10514Fb6441c40dae0E9219dab95e061373#contracts)
  * BountyFund - [0xCc29a774e6ba57C79C1B72b6C3d9ed9fCd653D9c](https://ropsten.etherscan.io/address/0xCc29a774e6ba57C79C1B72b6C3d9ed9fCd653D9c#contracts)
  * FractionalBalanceAllocator - [0x335cf6bd0fbAb68678AcA0450359a186f4c2735a](https://ropsten.etherscan.io/address/0x335cf6bd0fbAb68678AcA0450359a186f4c2735a#contracts)
* ResolutionEngineOperator - [0xDB8aa428dF513d79B21D1734724b725e61700116](https://ropsten.etherscan.io/address/0xDB8aa428dF513d79B21D1734724b725e61700116#contracts)

## Configuration

* NaiveTotalResolutionEngine
  * `amount = 1000` (I.e. the market will resolve if there is 1000 tokens staked in either direction)
* AlphaBetaGammaResolutionEngine
  * `alpha = 2` ("The total number of tokens staked on the market is more than alpha times the number of tokens posted for the Bounty")
  * `beta = 60%` ("The percentage of tokens staked on either option across the market exceeds beta %") 
  * `gamma = 3` ("The total number of addresses staking tokens exceeds gamma")

## Howto

* Assure you own stake tokens by calling [StakeToken's `balanceOf()` function](https://ropsten.etherscan.io/address/0x28811814228F19b0026D3A6B643dC66E5db8a6a4#readContract).
  * If you don't have stake tokens we'll mint for you. Current minters are Mark and Jens Ivar.
* Assign allowance to Oracle by calling [StakeToken's `approve(address spender, uint256 amount)` function](https://ropsten.etherscan.io/address/0x28811814228F19b0026D3A6B643dC66E5db8a6a4#writeContract) with amount greater than or equal to the amount you want to stake. If you want to stake multiple times you can approve of allowance equal to the total amount to be staked.
* Stake tokens by calling [Oracle's `stake(address _resolutionEngine, uint256 _verificationPhaseNumber, bool _status, uint256 _amount)` function](https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#writeContract).
* Call the metrics functions of the respective resolution engine ([NaiveTotalResolutionEngine](https://ropsten.etherscan.io/address/0xA80D3709A2DfeABb0Ff30B41Fad857630aD61E85#readContract) or [AlphaBetaGammaResolutionEngine](https://ropsten.etherscan.io/address/0x9eE4a10514Fb6441c40dae0E9219dab95e061373#readContract)). Also here you may check whether resolution criteria are met (`resolutionCriteriaMet`) and the amount needed to be staked in any of the two directions in order to meet the resolution criteria (`resolutionDeltaAmount()`).
* When a phase/market is resolved this may be verified by a bump in the resolution engine's `verificationPhaseNumber`.
* You may also inspect the state of both open and closed verification phases by the resolution engine's function `verificationPhaseByPhaseNumber()`
  * Values of `state`: `0` = unopened, `1` = opened (i.e. active, accepting stakes), `2` = closed
  * Values of `result`: `0`= null (no result), `1` = true, `2` = false
* You may stage payout with [Oracle's function `stagePayout(address _resolutionEngine, uint256 _firstVerificationPhaseNumber, uint256 _lastVerificationPhaseNumber)`].(https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#writeContract)
* Finally you may withdraw with [Oracle's function `withdraw(address _resolutionEngine, uint256 _amount)`](https://ropsten.etherscan.io/address/0xdc6cc91DD9353F583194060FAebCf5904E9b9d62#writeContract).