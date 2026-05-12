export default function LeandreLeandreSite() {
  return (
    <div className="min-h-screen bg-black text-white font-sans">
      {/* Hero Section */}
      <section className="relative bg-gradient-to-b from-black to-zinc-900 py-20 px-6 text-center">
        <div className="max-w-5xl mx-auto">
          <div className="inline-block border-4 border-yellow-500 rounded-full px-8 py-6 mb-6">
            <h1 className="text-5xl md:text-7xl font-bold text-yellow-500">L&L</h1>
          </div>

          <h2 className="text-4xl md:text-6xl font-bold tracking-wide mb-4">
            LEANDRE & LEANDRE
          </h2>

          <p className="text-xl md:text-2xl text-yellow-400 mb-8">
            Déménagement professionnel et de luxe
          </p>

          <p className="max-w-3xl mx-auto text-lg text-zinc-300 mb-10 leading-relaxed">
            Service de déménagement résidentiel et commercial dans le Grand Montréal et les alentours.
            Fiabilité, rapidité et tranquillité d’esprit garanties.
          </p>

          <div className="flex flex-col md:flex-row gap-4 justify-center">
            <a
              href="tel:2637787355"
              className="bg-yellow-500 hover:bg-yellow-400 text-black font-bold px-8 py-4 rounded-2xl shadow-2xl transition"
            >
              Appeler Maintenant
            </a>

            <a
              href="mailto:leandrejeancamilleju@gmail.com"
              className="border border-yellow-500 text-yellow-500 hover:bg-yellow-500 hover:text-black px-8 py-4 rounded-2xl font-bold transition"
            >
              Envoyer un courriel
            </a>
          </div>
        </div>
      </section>

      {/* Services */}
      <section className="py-20 px-6 bg-zinc-950">
        <div className="max-w-6xl mx-auto">
          <h3 className="text-4xl font-bold text-center text-yellow-500 mb-14">
            Nos Services
          </h3>

          <div className="grid md:grid-cols-3 gap-8">
            {[
              {
                title: 'Déménagement Résidentiel',
                text: 'Maisons, condos et appartements avec soin et professionnalisme.'
              },
              {
                title: 'Déménagement Commercial',
                text: 'Transport rapide et efficace pour bureaux et commerces.'
              },
              {
                title: 'Livraison & Transport',
                text: 'Livraison locale sécuritaire dans tout le Grand Montréal.'
              },
              {
                title: 'Assemblage de meubles',
                text: 'Montage et démontage de meubles et équipements.'
              },
              {
                title: 'Emballage Professionnel',
                text: 'Protection optimale de vos biens les plus précieux.'
              },
              {
                title: 'Service Fiable',
                text: 'Une équipe professionnelle à votre écoute du début à la fin.'
              }
            ].map((service, index) => (
              <div
                key={index}
                className="bg-black border border-yellow-500/30 rounded-3xl p-8 shadow-xl hover:scale-105 transition"
              >
                <h4 className="text-2xl font-bold text-yellow-500 mb-4">
                  {service.title}
                </h4>
                <p className="text-zinc-300 leading-relaxed">
                  {service.text}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Why choose us */}
      <section className="py-20 px-6 bg-black">
        <div className="max-w-5xl mx-auto text-center">
          <h3 className="text-4xl font-bold text-yellow-500 mb-10">
            Pourquoi Nous Choisir ?
          </h3>

          <div className="grid md:grid-cols-3 gap-8 text-center">
            <div className="bg-zinc-900 rounded-3xl p-8 border border-yellow-500/20">
              <h4 className="text-2xl font-bold mb-3 text-yellow-400">Rapidité</h4>
              <p className="text-zinc-300">Un service efficace et ponctuel pour tous vos besoins.</p>
            </div>

            <div className="bg-zinc-900 rounded-3xl p-8 border border-yellow-500/20">
              <h4 className="text-2xl font-bold mb-3 text-yellow-400">Sécurité</h4>
              <p className="text-zinc-300">Vos biens sont transportés avec le plus grand soin.</p>
            </div>

            <div className="bg-zinc-900 rounded-3xl p-8 border border-yellow-500/20">
              <h4 className="text-2xl font-bold mb-3 text-yellow-400">Professionnalisme</h4>
              <p className="text-zinc-300">Une équipe respectueuse et expérimentée à votre service.</p>
            </div>
          </div>
        </div>
      </section>

      {/* Contact */}
      <section className="py-20 px-6 bg-zinc-950">
        <div className="max-w-4xl mx-auto text-center">
          <h3 className="text-5xl font-bold text-yellow-500 mb-8">
            Contactez-Nous
          </h3>

          <p className="text-xl text-zinc-300 mb-10">
            Soumission gratuite partout dans le Grand Montréal et les alentours.
          </p>

          <div className="bg-black rounded-3xl p-10 border border-yellow-500/30 shadow-2xl">
            <p className="text-3xl font-bold text-white mb-4">
              📞 263-778-7355
            </p>

            <p className="text-xl text-yellow-400 break-all">
              ✉️ leandrejeancamilleju@gmail.com
            </p>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-black border-t border-yellow-500/20 py-8 text-center text-zinc-500">
        <p>
          © 2026 Leandre & Leandre Déménagement — Tous droits réservés.
        </p>
      </footer>
    </div>
  )
}
