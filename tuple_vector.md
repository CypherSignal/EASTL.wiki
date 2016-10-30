# tuple_vector<Ts...>

tuple_vector is a new type of STL-compatible container intended to abstract and simplify the handling of a "structure of arrays" layout of data in memory. When done or applied properly, this can improve performance of some algorithms through cache-coherent data accesses or performing sensible SIMD, but keep the structure as a single container and permit a developer to continue to use existing algorithms in STL and the like.

## Motivation

As a foreword, this post - and implementation - will generally lean towards a focus on modern consumer x86 hardware from the last 5-6 years and going forward.

Typically, when focusing on an area of code that needs to have overall execution time reduced, there are several core approaches that may be taken:

1. Reduce the algorithmic complexity, which can typically yield 10-100x improvements in execution time e.g. removing memory allocations in a deep inner loop, or reducing the big-O that an algorithm uses 
2. Reduce the number of data accesses from memory, or otherwise spend less time waiting for data to move from one cache level to another, which can typically yield 2-10x improvements in execution time.
3. Transforming scalar code to SIMD, allowing the CPU to process more data per cycle on average, which can typically yield 2-5x improvements in execution time.
4. Other sorts of micro-optimizations like removing branches and the like, which can typically yield 1-2x improvements in execution time.

The main focus of tuple_vector is on #2, which is one major focus of "data-oriented-design" paradigms in programming. There is a lot of material on the matter, but [this presentation given by Mike Acton at CppCon 2014](https://www.youtube.com/watch?v=rX0ItVEVjHc) is a good introduction to a lot of the concepts and motivation behind it. Besides sheer data compression or reworking code to not hit a certain field unnecessarily, one common technique is to change a data layout from being "array of structures", such as what we may have with a typical Vector implementation, to "structure of arrays". It is worth noting that despite not being a focus of its design, tuple_vector should also simultaneously help with #3, by being able to better author and handle arrangements of data suited for SIMD code, as discussed in [this presentation given by Andreas Fredriksson at GDC 2015](http://www.gdcvault.com/play/1022249/SIMD-at-Insomniac-Games-How).

Consider the following, roughly inspired by Fredriksson's presentation, that we would write in typical STL (or EASTL) code:


	struct Particle
	{
		bool isActive;
		float pos[3];
		float vel[3];
		double age;
	};

	void updateParticles(float dt, vector<Particle>& particles)
	{
		for (auto& particle : particles)
		{
			if (particle->isActive)
			{
				particle->pos[0] += particle->vel[0] * dt;
				particle->pos[1] += particle->vel[1] * dt;
				particle->pos[2] += particle->vel[2] * dt;
				particle->age += dt;
			}
		}
	}

If we wanted to transform this so the particles container was not arranged as AoS but SoA, the direct approach would have to be with the following:


	struct Particles
	{
		vector<bool> isActive;
		vector<float> pos[3];
		vector<float> vel[3];
		vector<double> age;
	};

	void updateParticles(float dt, Particles& particles)
	{
		int numParticles = particles.isActive().size();
		for (int i = 0; i < numParticles; ++i)
		{
			if (particles.isActive[i])
			{
				particles.pos[0][i] += particles.vel[0][i] * dt;
				particles.pos[1][i] += particles.vel[1][i] * dt;
				particles.pos[2][i] += particles.vel[2][i] * dt;
				particles.age[i] += dt;
			}
		}
	}

On its own, this function is not that offensive. An index is added to iterate through the Vectors in a parallel fashion, and we've lost the ranged-for, but this still skips out on a lot of the other activity that goes on with the particles vector. There is now a lot of extra bookkeeping that has to be done for each field as new fields are added or removed as the program evolves, or more work when managing them - such as if a particle has to be removed, as suggested below:

	void removeDeadParticles(double maxAge, vector<Particle>& particles)
	{
		for (auto& iter = particles.begin(); iter != particles.end(); ++iter)
		{
			if (iter->age >= maxAge)
			{
				iter = particles.erase_unsorted(iter);
			}
		}
	}

versus,

	void removeDeadParticles(double maxAge, Particles& particles)
	{
		int numParticles = particles.isActive().size();
		for (int i = 0; i < numParticles; ++i)
		{
			if (particles.age[i] >= maxAge)
			{
				particles.pos[0].erase_unsorted(particles.pos[0].begin()+i);
				particles.pos[1].erase_unsorted(particles.pos[1].begin()+i);
				particles.pos[2].erase_unsorted(particles.pos[2].begin()+i);
				particles.vel[0].erase_unsorted(particles.vel[0].begin()+i);
				particles.vel[1].erase_unsorted(particles.vel[1].begin()+i);
				particles.vel[2].erase_unsorted(particles.vel[2].begin()+i);
				particles.isActive.erase_unsorted(particles.isActive.begin()+i);
				particles.age.erase_unsorted(particles.age.begin()+i);
				--i;
			}
		}
	}

In fact, the first example with vector<Particle>& may be simplified even further, by simply using an STL algorithm:

	void removeDeadParticles(double maxAge, vector<Particle>& particles)
	{
		particles.erase(
			remove_if(particles.begin(), particles.end(),
				[maxAge](const Particle& iter) { return iter->age >= maxAge; })
			);
	}

Doing something like this is impractical, if not impossible, because all of the STL algorithms, and C++ as a whole, prefers dealing with a single object, providing a single interface. This knock-on effect of having to write more code can become rather bothersome and error-prone as it accumulates - all to make one loop slightly faster.

This is the sort of thing that tuple_vector is intended to be used for, so that it can be slightly easier to manage the data without adding adverse complexity.

In this example, we would want to instead do the following with a tuple_vector:

	struct _pos0 { float val; };
	struct _pos1 { float val; };
	struct _pos2 { float val; };
	struct _vel0 { float val; };
	struct _vel1 { float val; };
	struct _vel2 { float val; };
	struct _age { double val; };

	typedef tuple_vector<bool, _pos0, _pos1, _pos2, _vel0, _vel1, _vel2, _age> Particles;

	void updateParticles(float dt, Particles& particles)
	{
		for (auto& particle : particles)
		{
			if (get<bool>(particle))
			{
				get<_pos0>(particle).val += get<_vel0>(particle).val * dt;
				get<_pos1>(particle).val += get<_vel1>(particle).val * dt;
				get<_pos2>(particle).val += get<_vel2>(particle).val * dt;
				get<_age>(particle).val += dt;
			}
		}
	}
	
	void removeDeadParticles(double maxAge, Particles& particles)
	{
		particles.erase(
			remove_if(particles.begin(), particles.end(),
				[maxAge](const Particles::iterator::reference particle) { return get<_age>(particle).val >= maxAge; })
			);
	}

It's not perfect, largely because of issues with tuple not being able to access fields by name, but rather only by type or index, resulting in some awkwardness in its declaration. However, it is still a significant improvement in terms of developer-facing code, while still having a similar data arrangement as the original SoA implementation.