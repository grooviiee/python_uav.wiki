Entities are defined at "core.py" 

World is constructed at "scenario.py"

self.num_uavs = world.num_uavs   # stores number of uavs
self.num_mbs = world.num_mbs
self.num_nodes = self.num_uavs + self.num_mbs
self.agents = self.world.agents

self.users
self.num_users


runner.py에서 env로부터 받은 action, state, reward를 통해서 학습을 진행한다.
1. Trainer 부분에서는 agent들의 각각 actor, critic network가 관리된다.
2. Buffer 부분에서 agent들마다의 footage가 저장된다.
3. Algorithm을 선택해서 학습을 진행한다.


trainer[agent_id]에서는 Algorithm을 Assign한다. 

`from algorithms.mappo import MAPPOAgentTrainer as TrainAlgo`

`from algorithms.algorithm.mappoPolicy import MAPPOAgentPolicy as Policy`


`policy = Policy(self.all_args,`

			`self.envs.observation_space[agent_id],`

			`share_observation_space,`

			`self.envs.action_space[agent_id],`

			`agent_id,`

			`device = self.device)`