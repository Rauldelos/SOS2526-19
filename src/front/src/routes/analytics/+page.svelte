<script>
  import { onDestroy, onMount } from 'svelte';

  /**
   * @typedef {Object} IntegratedPoint
   * @property {string} name
   * @property {number} x
   * @property {number} y
   * @property {number} z
   * @property {number} averageProductivityHour
   * @property {number} droughtImpact
   * @property {number} droughtDuration
   */

  /** @type {HTMLDivElement | undefined} */
  let chartContainer;

  /** @type {import('highcharts').Chart | undefined} */
  let chart;

  let cargando = $state(true);
  let error = $state('');
  let mensajeSinPaises = $state('');

  const API_WORKERS = '/api/v1/workers-productivity';
  const API_DROUGHTS = '/api/v1/drought-stats';

  /**
   * @param {unknown} valor
   * @returns {number | null}
   */
  function numeroFinito(valor) {
    const numero = Number(valor);
    return Number.isFinite(numero) ? numero : null;
  }

  /**
   * @param {unknown} valor
   * @returns {string}
   */
  function normalizarPais(valor) {
    return typeof valor === 'string' ? valor.trim() : '';
  }

  /**
   * @param {Response} respuesta
   * @returns {Promise<any[]>}
   */
  async function leerColeccion(respuesta) {
    if (respuesta.status === 404) {
      return [];
    }

    if (!respuesta.ok) {
      throw new Error('No se han podido obtener todos los datos necesarios para la visualizacion.');
    }

    const datos = await respuesta.json();
    return Array.isArray(datos) ? datos : [];
  }

  /**
   * @param {any[]} workers
   * @returns {Map<string, number>}
   */
  function agregarProductividad(workers) {
    /** @type {Map<string, { suma: number, total: number }>} */
    const acumulado = new Map();

    for (const item of workers) {
      const country = normalizarPais(item.country);
      const productivityHour = numeroFinito(item.productivity_hour);

      if (!country || productivityHour === null) {
        continue;
      }

      const actual = acumulado.get(country) ?? { suma: 0, total: 0 };
      actual.suma += productivityHour;
      actual.total += 1;
      acumulado.set(country, actual);
    }

    return new Map(
      Array.from(acumulado.entries()).map(([country, valor]) => [
        country,
        valor.suma / valor.total
      ])
    );
  }

  /**
   * @param {any[]} droughts
   * @returns {Map<string, { impact: number, duration: number }>}
   */
  function agregarSequias(droughts) {
    /** @type {Map<string, { impact: number, duration: number }>} */
    const acumulado = new Map();

    for (const item of droughts) {
      const country = normalizarPais(item.country);
      const severity = numeroFinito(item.severity_km2);
      const duration = numeroFinito(item.duration_day);

      if (!country || severity === null || duration === null) {
        continue;
      }

      const actual = acumulado.get(country) ?? { impact: 0, duration: 0 };
      actual.impact += severity * duration;
      actual.duration += duration;
      acumulado.set(country, actual);
    }

    return acumulado;
  }

  /**
   * @param {any[]} workers
   * @param {any[]} droughts
   * @returns {IntegratedPoint[]}
   */
  function construirDatosIntegrados(workers, droughts) {
    const productividadPorPais = agregarProductividad(workers);
    const sequiasPorPais = agregarSequias(droughts);

    return Array.from(productividadPorPais.keys())
      .filter((country) => sequiasPorPais.has(country))
      .map((country) => {
        const averageProductivityHour = productividadPorPais.get(country) ?? 0;
        const droughtData = sequiasPorPais.get(country) ?? { impact: 0, duration: 0 };

        return {
          name: country,
          x: averageProductivityHour,
          y: droughtData.impact,
          z: Math.max(droughtData.duration, 1),
          averageProductivityHour,
          droughtImpact: droughtData.impact,
          droughtDuration: droughtData.duration
        };
      });
  }

  /**
   * @param {number} valor
   * @returns {string}
   */
  function formatearNumero(valor) {
    return new Intl.NumberFormat('es-ES', {
      maximumFractionDigits: 2
    }).format(valor);
  }

  /**
   * @param {IntegratedPoint[]} datos
   */
  async function pintarGrafico(datos) {
    const Highcharts = (await import('highcharts')).default;
    await import('highcharts/highcharts-more');

    if (!chartContainer) {
      throw new Error('No se ha podido inicializar el contenedor del grafico.');
    }

    chart = Highcharts.chart(chartContainer, {
      chart: {
        type: 'bubble',
        plotBorderWidth: 1,
        zooming: {
          type: 'xy'
        }
      },
      title: {
        text: 'Productividad e impacto de sequias'
      },
      xAxis: {
        title: {
          text: 'Productividad por hora media'
        }
      },
      yAxis: {
        title: {
          text: 'Impacto acumulado de sequias'
        }
      },
      tooltip: {
        useHTML: true,
        pointFormatter() {
          const punto = /** @type {IntegratedPoint} */ (this.options);

          return `
            <strong>${this.name}</strong><br/>
            Productividad media: ${formatearNumero(punto.averageProductivityHour)}<br/>
            Impacto sequia: ${formatearNumero(punto.droughtImpact)}<br/>
            Duracion acumulada: ${formatearNumero(punto.droughtDuration)} dias
          `;
        }
      },
      series: [
        {
          type: 'bubble',
          name: 'Paises comunes',
          data: datos,
          minSize: 12,
          maxSize: 60
        }
      ],
      credits: {
        enabled: false
      }
    });
  }

  async function cargarVisualizacion() {
    try {
      const [workers, droughts] = await Promise.all([
        fetch(API_WORKERS).then(leerColeccion),
        fetch(API_DROUGHTS).then(leerColeccion)
      ]);

      const datosIntegrados = construirDatosIntegrados(workers, droughts);

      if (datosIntegrados.length === 0) {
        mensajeSinPaises =
          'No hay paises comunes entre las APIs para construir la visualizacion integrada.';
      }

      await pintarGrafico(datosIntegrados);
    } catch (err) {
      error = err instanceof Error ? err.message : 'Ha ocurrido un error al cargar la visualizacion.';
    } finally {
      cargando = false;
    }
  }

  onMount(() => {
    cargarVisualizacion();
  });

  onDestroy(() => {
    if (chart) {
      chart.destroy();
    }
  });
</script>

<svelte:head>
  <title>Analytics integrado</title>
</svelte:head>

<main class="analytics-page">
  <header>
    <p class="eyebrow">Visualizacion integrada</p>
    <h1>Productividad e impacto ambiental</h1>
  </header>

  {#if cargando}
    <p class="estado">Cargando visualizacion...</p>
  {:else if error}
    <div class="mensaje mensaje-error">{error}</div>
  {:else if mensajeSinPaises}
    <div class="mensaje mensaje-info">{mensajeSinPaises}</div>
  {/if}

  <section class="chart-card" aria-label="Grafico integrado de analytics">
    <div class="grafico" bind:this={chartContainer}></div>
  </section>

  <section class="descripcion">
    <h2>Descripcion</h2>
    <p>
      Esta visualizacion integra las APIs de workers-productivity y drought-stats utilizando el
      pais como dimension comun. El eje X muestra la productividad por hora media. El eje Y muestra
      el impacto acumulado de sequias, calculado como severity_km2 multiplicado por duration_day en
      cada registro. El tamano de la burbuja representa la duracion acumulada de las sequias.
    </p>
  </section>
</main>

<style>
  :global(body) {
    margin: 0;
    background: #f6f7f9;
    color: #17202a;
    font-family: Arial, sans-serif;
  }

  .analytics-page {
    max-width: 1180px;
    margin: 0 auto;
    padding: 1.5rem;
  }

  header {
    margin-bottom: 1rem;
  }

  .eyebrow {
    margin: 0 0 0.25rem;
    color: #5f6b7a;
    font-size: 0.85rem;
    font-weight: 700;
    text-transform: uppercase;
  }

  h1,
  h2 {
    margin: 0;
  }

  h1 {
    font-size: 2rem;
  }

  h2 {
    font-size: 1.15rem;
  }

  .estado {
    color: #475569;
    font-weight: 700;
  }

  .mensaje {
    margin: 1rem 0;
    padding: 0.9rem 1rem;
    border-radius: 8px;
    font-weight: 700;
  }

  .mensaje-error {
    background: #fdecec;
    border: 1px solid #d98d8d;
    color: #8f1d1d;
  }

  .mensaje-info {
    background: #eef5ff;
    border: 1px solid #9ec5fe;
    color: #1e4f8f;
  }

  .chart-card,
  .descripcion {
    background: #ffffff;
    border: 1px solid #e1e6ef;
    border-radius: 8px;
    box-shadow: 0 8px 22px rgba(24, 39, 75, 0.05);
  }

  .chart-card {
    padding: 1rem;
  }

  .grafico {
    width: 100%;
    min-height: 540px;
  }

  .descripcion {
    margin-top: 1rem;
    padding: 1rem;
  }

  .descripcion p {
    margin: 0.75rem 0 0;
    color: #374151;
    line-height: 1.6;
  }

  @media (max-width: 760px) {
    .analytics-page {
      padding: 1rem;
    }

    h1 {
      font-size: 1.5rem;
    }

    .grafico {
      min-height: 420px;
    }
  }
</style>
