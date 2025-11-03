<template>
  <div class="py-4 container-fluid">
    <div class="row">
      <!-- Website Traffic -->
      <div class="col-xl-3 col-sm-6 mb-xl-0 mb-4">
        <mini-statistics-card
          title="{ text: 'Website Traffic', value: '45,321' }"
          :title="{ text: 'Website Traffic', value: '45,321' }"
          detail="<span class='text-success text-sm font-weight-bolder'>+12%</span> than last month"
          :icon="{
            name: 'trending_up',
            color: 'text-white',
            background: 'info',
          }"
        />
      </div>

      <!-- Conversions -->
      <div class="col-xl-3 col-sm-6 mb-xl-0 mb-4">
        <mini-statistics-card
          :title="{ text: 'Conversions', value: '3,247' }"
          detail="<span class='text-success text-sm font-weight-bolder'>+8%</span> than last month"
          :icon="{
            name: 'leaderboard',
            color: 'text-white',
            background: 'success',
          }"
        />
      </div>

      <!-- Revenue -->
      <div class="col-xl-3 col-sm-6 mb-xl-0 mb-4">
        <mini-statistics-card
          :title="{ text: 'Revenue', value: '$148,290' }"
          detail="<span class='text-success text-sm font-weight-bolder'>+15%</span> than last month"
          :icon="{
            name: 'store',
            color: 'text-white',
            background: 'warning',
          }"
        />
      </div>

      <!-- ROI -->
      <div class="col-xl-3 col-sm-6">
        <mini-statistics-card
          :title="{ text: 'ROI', value: '284%' }"
          detail="<span class='text-success text-sm font-weight-bolder'>+5%</span> than last month"
          :icon="{
            name: 'assessment',
            color: 'text-white',
            background: 'primary',
          }"
        />
      </div>
    </div>

    <!-- Charts Row -->
    <div class="mt-4 row">
      <!-- Website Traffic Trends -->
      <div class="mb-4 col-lg-7">
        <chart-holder-card
          color="dark"
          title="Website Traffic"
          subtitle="<span class='font-weight-bold'>+15% increase</span> in sessions this month"
          update="updated 10 minutes ago"
        >
          <reports-line-chart
            id="traffic-chart"
            :chart="{
              labels: [
                'Jan',
                'Feb',
                'Mar',
                'Apr',
                'May',
                'Jun',
                'Jul',
                'Aug',
                'Sep',
                'Oct',
                'Nov',
                'Dec',
              ],
              datasets: {
                label: 'Sessions',
                data: [28000, 32000, 35000, 38000, 41000, 44000, 46000, 47000, 45000, 43000, 45000, 48000],
              },
            }"
            height="250"
          />
        </chart-holder-card>
      </div>

      <!-- Campaign Performance -->
      <div class="mb-4 col-lg-5">
        <chart-holder-card
          color="success"
          title="Campaign Performance"
          subtitle="<span class='font-weight-bold'>Top campaigns</span> by conversion rate"
          update="updated 1 hour ago"
        >
          <reports-bar-chart
            id="campaigns-chart"
            :chart="{
              labels: ['Email', 'Social', 'Search', 'Display', 'Video'],
              datasets: {
                label: 'Conversions',
                data: [850, 720, 650, 480, 340],
              },
            }"
            height="250"
          />
        </chart-holder-card>
      </div>
    </div>

    <!-- Marketing Channels Row -->
    <div class="mt-4 row">
      <div class="mb-4 col-lg-12">
        <div class="card">
          <div class="p-3 pb-0 card-header">
            <h6 class="mb-0">Marketing Channels Performance</h6>
            <p class="text-sm">Key metrics across all marketing channels</p>
          </div>
          <div class="p-3 card-body">
            <div class="row">
              <!-- Email Marketing -->
              <div class="col-lg-3 col-md-6 col-12">
                <div class="border-radius-md border d-flex flex-column p-3 h-100">
                  <div class="d-flex align-items-center mb-3">
                    <div class="icon icon-shape bg-gradient-info shadow text-center border-radius-md">
                      <i class="material-icons opacity-10">email</i>
                    </div>
                    <div class="ms-3">
                      <h6 class="mb-0 text-sm">Email Marketing</h6>
                    </div>
                  </div>
                  <div class="mt-auto">
                    <p class="text-xs text-secondary mb-1">Open Rate</p>
                    <h6 class="mb-2">24.8%</h6>
                    <p class="text-xs text-secondary mb-1">Click Rate</p>
                    <h6 class="mb-2">4.2%</h6>
                    <p class="text-xs text-secondary mb-1">Subscribers</p>
                    <h6 class="mb-0">18,543</h6>
                  </div>
                </div>
              </div>

              <!-- Social Media -->
              <div class="col-lg-3 col-md-6 col-12">
                <div class="border-radius-md border d-flex flex-column p-3 h-100">
                  <div class="d-flex align-items-center mb-3">
                    <div class="icon icon-shape bg-gradient-primary shadow text-center border-radius-md">
                      <i class="material-icons opacity-10">thumb_up</i>
                    </div>
                    <div class="ms-3">
                      <h6 class="mb-0 text-sm">Social Media</h6>
                    </div>
                  </div>
                  <div class="mt-auto">
                    <p class="text-xs text-secondary mb-1">Engagement Rate</p>
                    <h6 class="mb-2">5.7%</h6>
                    <p class="text-xs text-secondary mb-1">Followers</p>
                    <h6 class="mb-2">127,893</h6>
                    <p class="text-xs text-secondary mb-1">Reach</p>
                    <h6 class="mb-0">342K</h6>
                  </div>
                </div>
              </div>

              <!-- Paid Ads -->
              <div class="col-lg-3 col-md-6 col-12">
                <div class="border-radius-md border d-flex flex-column p-3 h-100">
                  <div class="d-flex align-items-center mb-3">
                    <div class="icon icon-shape bg-gradient-warning shadow text-center border-radius-md">
                      <i class="material-icons opacity-10">ads_click</i>
                    </div>
                    <div class="ms-3">
                      <h6 class="mb-0 text-sm">Paid Advertising</h6>
                    </div>
                  </div>
                  <div class="mt-auto">
                    <p class="text-xs text-secondary mb-1">CPC</p>
                    <h6 class="mb-2">$1.24</h6>
                    <p class="text-xs text-secondary mb-1">CTR</p>
                    <h6 class="mb-2">3.8%</h6>
                    <p class="text-xs text-secondary mb-1">Ad Spend</p>
                    <h6 class="mb-0">$12,450</h6>
                  </div>
                </div>
              </div>

              <!-- Content Marketing -->
              <div class="col-lg-3 col-md-6 col-12">
                <div class="border-radius-md border d-flex flex-column p-3 h-100">
                  <div class="d-flex align-items-center mb-3">
                    <div class="icon icon-shape bg-gradient-success shadow text-center border-radius-md">
                      <i class="material-icons opacity-10">article</i>
                    </div>
                    <div class="ms-3">
                      <h6 class="mb-0 text-sm">Content Marketing</h6>
                    </div>
                  </div>
                  <div class="mt-auto">
                    <p class="text-xs text-secondary mb-1">Blog Views</p>
                    <h6 class="mb-2">89,234</h6>
                    <p class="text-xs text-secondary mb-1">Avg. Time</p>
                    <h6 class="mb-2">4m 32s</h6>
                    <p class="text-xs text-secondary mb-1">Articles</p>
                    <h6 class="mb-0">127</h6>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Lead Generation & Conversion Funnel -->
    <div class="mt-4 row">
      <!-- Lead Generation -->
      <div class="mb-4 col-lg-5">
        <div class="card h-100">
          <div class="p-3 pb-0 card-header">
            <h6 class="mb-0">Lead Generation</h6>
            <p class="text-sm">New leads by source this month</p>
          </div>
          <div class="p-3 card-body">
            <div class="d-flex justify-content-between align-items-center mb-3 pb-3 border-bottom">
              <div>
                <p class="text-xs mb-1 text-secondary">Organic Search</p>
                <h6 class="mb-0">1,247 leads</h6>
              </div>
              <div class="text-end">
                <span class="text-success text-sm font-weight-bolder">+18%</span>
              </div>
            </div>
            <div class="d-flex justify-content-between align-items-center mb-3 pb-3 border-bottom">
              <div>
                <p class="text-xs mb-1 text-secondary">Social Media</p>
                <h6 class="mb-0">892 leads</h6>
              </div>
              <div class="text-end">
                <span class="text-success text-sm font-weight-bolder">+12%</span>
              </div>
            </div>
            <div class="d-flex justify-content-between align-items-center mb-3 pb-3 border-bottom">
              <div>
                <p class="text-xs mb-1 text-secondary">Email Campaigns</p>
                <h6 class="mb-0">634 leads</h6>
              </div>
              <div class="text-end">
                <span class="text-success text-sm font-weight-bolder">+8%</span>
              </div>
            </div>
            <div class="d-flex justify-content-between align-items-center mb-3 pb-3 border-bottom">
              <div>
                <p class="text-xs mb-1 text-secondary">Paid Ads</p>
                <h6 class="mb-0">543 leads</h6>
              </div>
              <div class="text-end">
                <span class="text-danger text-sm font-weight-bolder">-3%</span>
              </div>
            </div>
            <div class="d-flex justify-content-between align-items-center">
              <div>
                <p class="text-xs mb-1 text-secondary">Referrals</p>
                <h6 class="mb-0">287 leads</h6>
              </div>
              <div class="text-end">
                <span class="text-success text-sm font-weight-bolder">+22%</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Conversion Funnel -->
      <div class="mb-4 col-lg-7">
        <div class="card h-100">
          <div class="p-3 pb-0 card-header">
            <h6 class="mb-0">Conversion Funnel</h6>
            <p class="text-sm">User journey from visit to conversion</p>
          </div>
          <div class="p-3 card-body">
            <div class="row">
              <div class="col-12">
                <!-- Visitors -->
                <div class="mb-3">
                  <div class="d-flex justify-content-between mb-2">
                    <span class="text-sm font-weight-bold">Website Visitors</span>
                    <span class="text-sm font-weight-bold">45,321</span>
                  </div>
                  <div class="progress" style="height: 30px">
                    <div
                      class="progress-bar bg-gradient-info"
                      role="progressbar"
                      style="width: 100%"
                      aria-valuenow="100"
                      aria-valuemin="0"
                      aria-valuemax="100"
                    >
                      100%
                    </div>
                  </div>
                </div>

                <!-- Engaged Users -->
                <div class="mb-3">
                  <div class="d-flex justify-content-between mb-2">
                    <span class="text-sm font-weight-bold">Engaged Users</span>
                    <span class="text-sm font-weight-bold">18,234</span>
                  </div>
                  <div class="progress" style="height: 30px">
                    <div
                      class="progress-bar bg-gradient-primary"
                      role="progressbar"
                      style="width: 40.2%"
                      aria-valuenow="40.2"
                      aria-valuemin="0"
                      aria-valuemax="100"
                    >
                      40.2%
                    </div>
                  </div>
                </div>

                <!-- Leads -->
                <div class="mb-3">
                  <div class="d-flex justify-content-between mb-2">
                    <span class="text-sm font-weight-bold">Qualified Leads</span>
                    <span class="text-sm font-weight-bold">6,892</span>
                  </div>
                  <div class="progress" style="height: 30px">
                    <div
                      class="progress-bar bg-gradient-warning"
                      role="progressbar"
                      style="width: 15.2%"
                      aria-valuenow="15.2"
                      aria-valuemin="0"
                      aria-valuemax="100"
                    >
                      15.2%
                    </div>
                  </div>
                </div>

                <!-- Conversions -->
                <div class="mb-0">
                  <div class="d-flex justify-content-between mb-2">
                    <span class="text-sm font-weight-bold">Conversions</span>
                    <span class="text-sm font-weight-bold">3,247</span>
                  </div>
                  <div class="progress" style="height: 30px">
                    <div
                      class="progress-bar bg-gradient-success"
                      role="progressbar"
                      style="width: 7.2%"
                      aria-valuenow="7.2"
                      aria-valuemin="0"
                      aria-valuemax="100"
                    >
                      7.2%
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Top Campaigns -->
    <div class="mt-4 row">
      <div class="col-12">
        <div class="card">
          <div class="p-3 pb-0 card-header">
            <h6 class="mb-0">Top Performing Campaigns</h6>
            <p class="text-sm">Current active campaigns ranked by performance</p>
          </div>
          <div class="p-3 card-body">
            <div class="table-responsive">
              <table class="table align-items-center mb-0">
                <thead>
                  <tr>
                    <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7">
                      Campaign
                    </th>
                    <th class="text-uppercase text-secondary text-xxs font-weight-bolder opacity-7 ps-2">
                      Channel
                    </th>
                    <th class="text-center text-uppercase text-secondary text-xxs font-weight-bolder opacity-7">
                      Impressions
                    </th>
                    <th class="text-center text-uppercase text-secondary text-xxs font-weight-bolder opacity-7">
                      Clicks
                    </th>
                    <th class="text-center text-uppercase text-secondary text-xxs font-weight-bolder opacity-7">
                      Conversions
                    </th>
                    <th class="text-center text-uppercase text-secondary text-xxs font-weight-bolder opacity-7">
                      ROI
                    </th>
                    <th class="text-secondary opacity-7"></th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td>
                      <div class="d-flex px-2 py-1">
                        <div class="d-flex flex-column justify-content-center">
                          <h6 class="mb-0 text-sm">Summer Sale 2025</h6>
                          <p class="text-xs text-secondary mb-0">Status: Active</p>
                        </div>
                      </div>
                    </td>
                    <td>
                      <p class="text-xs font-weight-bold mb-0">Email + Social</p>
                    </td>
                    <td class="align-middle text-center text-sm">
                      <span class="text-secondary text-xs font-weight-bold">127,452</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">5,234</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">892</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="badge badge-sm bg-gradient-success">324%</span>
                    </td>
                  </tr>
                  <tr>
                    <td>
                      <div class="d-flex px-2 py-1">
                        <div class="d-flex flex-column justify-content-center">
                          <h6 class="mb-0 text-sm">New Product Launch</h6>
                          <p class="text-xs text-secondary mb-0">Status: Active</p>
                        </div>
                      </div>
                    </td>
                    <td>
                      <p class="text-xs font-weight-bold mb-0">Google Ads</p>
                    </td>
                    <td class="align-middle text-center text-sm">
                      <span class="text-secondary text-xs font-weight-bold">89,234</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">3,892</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">634</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="badge badge-sm bg-gradient-success">289%</span>
                    </td>
                  </tr>
                  <tr>
                    <td>
                      <div class="d-flex px-2 py-1">
                        <div class="d-flex flex-column justify-content-center">
                          <h6 class="mb-0 text-sm">Brand Awareness Q2</h6>
                          <p class="text-xs text-secondary mb-0">Status: Active</p>
                        </div>
                      </div>
                    </td>
                    <td>
                      <p class="text-xs font-weight-bold mb-0">Display Ads</p>
                    </td>
                    <td class="align-middle text-center text-sm">
                      <span class="text-secondary text-xs font-weight-bold">234,892</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">2,134</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">287</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="badge badge-sm bg-gradient-info">245%</span>
                    </td>
                  </tr>
                  <tr>
                    <td>
                      <div class="d-flex px-2 py-1">
                        <div class="d-flex flex-column justify-content-center">
                          <h6 class="mb-0 text-sm">Newsletter Campaign</h6>
                          <p class="text-xs text-secondary mb-0">Status: Active</p>
                        </div>
                      </div>
                    </td>
                    <td>
                      <p class="text-xs font-weight-bold mb-0">Email</p>
                    </td>
                    <td class="align-middle text-center text-sm">
                      <span class="text-secondary text-xs font-weight-bold">18,543</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">1,523</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="text-secondary text-xs font-weight-bold">234</span>
                    </td>
                    <td class="align-middle text-center">
                      <span class="badge badge-sm bg-gradient-warning">198%</span>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import MiniStatisticsCard from "./components/MiniStatisticsCard.vue";
import ChartHolderCard from "./components/ChartHolderCard.vue";
import ReportsLineChart from "@/examples/Charts/ReportsLineChart.vue";
import ReportsBarChart from "@/examples/Charts/ReportsBarChart.vue";

export default {
  name: "Dashboard",
  components: {
    MiniStatisticsCard,
    ChartHolderCard,
    ReportsLineChart,
    ReportsBarChart,
  },
  data() {
    return {
      // Data can be added here if needed for dynamic content
    };
  },
};
</script>

<style scoped>
.border {
  border: 1px solid #dee2e6;
}
</style>
