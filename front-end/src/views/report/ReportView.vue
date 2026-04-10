<template>
	<app-content class="h-panel">
		<Loading text="数据加载中..." :loading="loading"></Loading>
		<div class="h-panel-bar">
			<span class="h-panel-title"><template v-if="report">{{report.name}}</template>&nbsp;</span>
			<Button class="float-right" @click="$router.back()">返回</Button>
		</div>
		<div class="margin-top margin-left margin-right">
			<account-date-choose v-model="accountDate"/>
			<span class="float-right">
				<Button color="primary" @click="printReport">打印</Button>
				<Button color="primary" @click="exportExcel" style="margin-left: 10px;">导出Excel</Button>
			</span>
			<router-link tag="button" class="h-btn float-right" v-if="User.role!=='View'" :to="{name:'TemplateForm',params:{templateId:reportId}}" style="margin-right: 10px;">编辑数据项</router-link>
		</div>
		<div class="h-panel-body">
			<Table class="small-td" :datas="templateItems" selectRow border v-if="report.type==0">
				<TableItem title="名称">
					<div slot-scope="{data}" :class="{'font-bold':data.isBolder}" :style="{paddingLeft:((data.level-1)*15)+'px'}">{{data.title}}</div>
				</TableItem>
				<TableItem title="行次">
					<template slot-scope="{data}">
						{{data.isClassified ? '':data.lineNum>-1?data.lineNum:''}}
					</template>
				</TableItem>
				<TableItem title="本年累计金额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.id]?reportData[data.id].currentYearAmount:''|numFormat}}
					</template>
				</TableItem>
				<TableItem title="本期金额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.id]?reportData[data.id].currentPeriodAmount:''|numFormat}}
					</template>
				</TableItem>
			</Table>
			<Table :datas="templateItemsRender" selectRow border v-else-if="report.type == 1">
				<TableItem title="资产">
					<div slot-scope="{data}" :class="{'font-bold':data.isBolder}" :style="{paddingLeft:((data.level-1)*15)+'px'}">{{data.title}}</div>
				</TableItem>
				<TableItem title="行次">
					<template slot-scope="{data}">
						{{data.isClassified ? '':data.lineNum>-1?data.lineNum:''}}
					</template>
				</TableItem>
				<TableItem title="期末余额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.id]?reportData[data.id].currentPeriodAmount:''|numFormat}}
					</template>
				</TableItem>
				<TableItem title="年初余额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.id]?reportData[data.id].currentYearAmount:''|numFormat}}
					</template>
				</TableItem>
				<TableItem title="负债和所有者权益">
					<div slot-scope="{data}" :class="{'font-bold':data.fs_isBolder}" :style="{paddingLeft:((data.fs_level-1)*15)+'px'}">{{data.fs_title}}</div>
				</TableItem>
				<TableItem title="行次">
					<template slot-scope="{data}">
						{{data.fs_isClassified ? '':data.fs_lineNum>-1?data.fs_lineNum:''}}
					</template>
				</TableItem>
				<TableItem title="期末余额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.fs_id]?reportData[data.fs_id].currentPeriodAmount:''|numFormat}}
					</template>
				</TableItem>
				<TableItem title="年初余额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.fs_id]?reportData[data.fs_id].currentYearAmount:''|numFormat}}
					</template>
				</TableItem>
			</Table>
			<Table class="small-td" :datas="templateItemsRender" selectRow border v-else-if="report.type == 2">
				<TableItem title="项目">
					<div slot-scope="{data}" :class="{'font-bold':data.isBolder}" :style="{paddingLeft:((data.level-1)*15)+'px'}">{{data.title}}</div>
				</TableItem>
				<TableItem title="行次">
					<template slot-scope="{data}">
						{{data.isClassified ? '':data.lineNum>-1?data.lineNum:''}}
					</template>
				</TableItem>
				<TableItem title="本年累计金额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.id]?reportData[data.id].currentYearAmount:''|numFormat}}
					</template>
				</TableItem>
				<TableItem title="本期金额" align="right">
					<template slot-scope="{data}">
						{{reportData[data.id]?reportData[data.id].currentPeriodAmount:''|numFormat}}
					</template>
				</TableItem>
			</Table>
		</div>
	</app-content>
</template>

<script>
	import {mapState} from 'vuex'
	import XLSX from 'xlsx'

	export default {
		name: "ReportView.vue",
		props: {
			reportId: [Number, String]
		},
		data() {
			return {
				report: {},
				reportData: {},
				accountDate: null,
				loading: false
			}
		},
		computed: {
			...mapState(['User']),
			templateItems() {
				return this.report ? this.report.items : [];
			},
			templateItemsRender() {
				if (this.report.type === 1) {
					//资产负债表：左边资产，右边负债和净资产
					let zc = this.templateItems.filter(val => val.type === 0);
					let sq = this.templateItems.filter(val => val.type !== 0);
					sq.forEach((val, index) => {
						let changeObj = {
							fs_id: val.id,
							fs_lineNum: val.lineNum,
							fs_isBolder: val.isBolder,
							fs_level: val.level,
							fs_isClassified: val.isClassified,
							fs_title: val.title
						};
						if (zc[index]) {
							Object.assign(zc[index], changeObj);
						}
					});
					return zc;
				} else if (this.report.type === 2) {
					//现金流量表：单列显示
					return this.templateItems;
				}
				return this.templateItems;
			}
		},
		watch: {
			accountDate() {
				this.loadReport();
			},
			reportId() {
				this.loadReport();
			}
		},
		methods: {
			loadReport() {
				Api.report.template.load(this.reportId).then(({data}) => {
					this.report = data;
					this.$nextTick(this.loadReportData);
				});
			},
			loadReportData() {
				this.loading = true;
				Api.report.view(this.reportId, {accountDate: this.accountDate}).then(({data}) => {
					this.reportData = data;
				}).finally(() => this.loading = false);
			},
			printReport() {
				// 创建打印内容
				let printWindow = window.open('', '_blank');
				let reportName = this.report ? this.report.name : '报表';
				let accountDateStr = this.accountDate ? this.formatPrintDate(this.accountDate) : '';
				
				// 根据报表类型决定列标题
				let col3 = '本年累计';
				let col4 = '本期';
				if (this.report && this.report.type === 1) {
					col3 = '期末余额';
					col4 = '年初余额';
				}
				
				let html = `
					<html>
					<head>
						<meta charset="utf-8">
						<title>${reportName}</title>
						<style>
							body { font-family: "SimSun", "宋体", sans-serif; font-size: 12px; margin: 20px; }
							h2 { text-align: center; margin: 10px 0; }
							.info { text-align: center; color: #666; margin-bottom: 20px; }
							table { border-collapse: collapse; width: 100%; }
							td, th { border: 1px solid #333; padding: 4px 8px; text-align: center; font-size: 11px; }
							th { background: #f5f5f5; }
							.title-left { text-align: left; }
							.num-right { text-align: right; }
							.bold { font-weight: bold; }
							@page { size: A4 landscape; margin: 10mm; }
							@media print { body { margin: 0; } }
						</style>
					</head>
					<body>
						<h2>${reportName}</h2>
						<p class="info">会计期间：${accountDateStr}</p>
						<table>
							<tr>
								<th style="width:40%">项目</th>
								<th style="width:10%">行次</th>
								<th style="width:25%">${col3}</th>
								<th style="width:25%">${col4}</th>
							</tr>
				`;
				
				// 添加数据行
				this.templateItems.forEach(item => {
					let titleStyle = item.isBolder ? 'bold' : 'title-left';
					let padding = item.level > 1 ? 'padding-left:' + ((item.level - 1) * 15 + 10) + 'px' : 'padding-left:10px';
					let lineNum = item.isClassified ? '' : (item.lineNum > 0 ? item.lineNum : '');
					let yearAmount = this.reportData[item.id] ? this.formatNumber(this.reportData[item.id].currentYearAmount) : '0';
					let periodAmount = this.reportData[item.id] ? this.formatNumber(this.reportData[item.id].currentPeriodAmount) : '0';
					html += `<tr><td class="${titleStyle}" style="${padding}">${item.title}</td><td>${lineNum}</td><td class="num-right">${yearAmount}</td><td class="num-right">${periodAmount}</td></tr>`;
				});
				
				html += '</table></body></html>';
				
				printWindow.document.write(html);
				printWindow.document.close();
				setTimeout(() => printWindow.print(), 500);
			},
			formatNumber(num) {
				if (num == null || num === '') return '0';
				return Number(num).toLocaleString('zh-CN', {minimumFractionDigits: 2, maximumFractionDigits: 2});
			},
			formatPrintDate(accountDate) {
				// 将会计期间转为最后一天，如 2026-01 -> 2026-01-31
				if (!accountDate) return '';
				let date = new Date(accountDate);
				let year = date.getFullYear();
				let month = date.getMonth() + 1;
				// 获取该月最后一天
				let lastDay = new Date(year, month, 0).getDate();
				return year + '-' + String(month).padStart(2, '0') + '-' + String(lastDay).padStart(2, '0');
			},
			exportExcel() {
			try {
				let items = this.templateItems;
				if (!items || items.length === 0) {
					this.$Message.warn('没有数据可导出');
					return;
				}
				
				var XLSX = require('xlsx');
				let wb = XLSX.utils.book_new();
				let rows = [];
				
				rows.push(['项目', '行次', '本年累计', '本期']);
				
				let reportData = this.reportData || {};
				
				for (let i = 0; i < items.length; i++) {
					let itm = items[i];
					if (!itm) continue;
					let title = itm.title || '';
					let lineNum = (itm.isClassified === false && itm.lineNum > 0) ? itm.lineNum : '';
					let itmData = reportData[itm.id] || {};
					let yearAmt = Number(itmData.currentYearAmount) || 0;
					let periodAmt = Number(itmData.currentPeriodAmount) || 0;
					rows.push([title, lineNum, yearAmt, periodAmt]);
				}
				
				let ws = XLSX.utils.aoa_to_sheet(rows);
				let title = (this.report && this.report.name) ? this.report.name : '报表';
				XLSX.utils.book_append_sheet(wb, ws, title);
				XLSX.writeFile(wb, title + '_' + (this.accountDate || '') + '.xlsx');
			} catch(e) {
				console.error('Export error:', e);
				this.$Message.error('导出失败: ' + e.message);
			}
		}
		}
	}
</script>

<style scoped>
	div.font-bold {
		font-size: 14px;
	}
</style>